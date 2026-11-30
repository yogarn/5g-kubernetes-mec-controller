# 5g-kubernetes-mec-controller

Code for my undergraduate thesis: SLO-based scaling and user mobility-aware
placement on a Kubernetes cluster in a 5G Standalone two-tier MEC testbed
(Open5GS + UERANSIM, K3s).

The application is a pedestrian detection service (YOLO11n, ONNX Runtime). It
runs on the AN-MEC nodes next to each gNB (`gnb1`, `gnb-2`, `gnb-3`) and on the
CN-MEC node (`core-5g`). Two things are compared against plain Kubernetes:

- **Scaling**: an HPA that scales on the p90 response time reported by the UEs,
  instead of the usual CPU utilization HPA.
- **Placement**: a custom scheduler and descheduler that place Pods on the node
  where the requests come from, instead of the default scheduler.

## Layout

```
apps/pedestrian-detection/   the application (Flask + Gunicorn + ONNX Runtime)
autoscaler/                  HPA manifests (CPU baseline and SLO-based)
placement/                   custom scheduler and descheduler (Go)
collector/                   UE Collector, receives response times from the UEs
telemetry/                   Prometheus, Node Exporter, Grafana, Prometheus Adapter
offloader/                   vertical offloading to CN-MEC (Envoy + xDS)
benchmark/                   request client that runs on the UE host
experiments/                 campaign runner (phases, UE movement, data collection)
utils/                       helpers used by the campaign (tc delay, UE lifecycle, sampling, plots)
open5gs/                     changes on top of the base Open5GS testbed
deploy/final/                rendered manifests for every experiment and method
results/                     data from the final runs used in the thesis
```

## Testbed

The base 5G testbed is
[rayhanegar/Open5GS-Testbed](https://github.com/rayhanegar/Open5GS-Testbed)
(K3s + Calico). What I added on top of it is in `open5gs/`. The UEs run on a
separate host outside the cluster with UERANSIM `nr-ue`.

Images are pushed to the in-cluster registry at `10.34.211.140:30500`. Change
the addresses in the manifests and in `experiments/*.yaml` if your setup is
different.

## Setup

Monitoring and the UE Collector:

```bash
kubectl apply -f telemetry/
kubectl apply -f collector/manifest.yaml
```

Scheduler and descheduler:

```bash
docker build -t localhost:30500/placement-controller:latest placement
docker push localhost:30500/placement-controller:latest
kubectl apply -f placement/deploy.yaml
```

The application needs the ONNX model first:

```bash
pip install -r apps/pedestrian-detection/requirements-export.txt
python apps/pedestrian-detection/export_model.py --weights yolo11n.pt --size 320
docker build -t localhost:30500/pedestrian-detection:latest apps/pedestrian-detection
docker push localhost:30500/pedestrian-detection:latest
```

The collector and offloader images are built the same way from
`collector/Dockerfile` and `offloader/Dockerfile` (build from the repo root).

Python environment on the core node and on the UE host, then register the UEs
in Open5GS:

```bash
bash experiments/run.sh setup
.venv/bin/python -m utils.provision_ues --inventory path/to/inventory.yaml --apply
bash experiments/run.sh check
```

## Running the experiments

There are three experiments, each with 7 phases of 120 s:

| Script | Experiment |
|---|---|
| `run-scaling-local.sh` | scaling with fixed placement (CPU HPA vs SLO-based HPA) |
| `run-vertical-mobility.sh` | placement with 9 fixed replicas (default scheduler vs custom scheduler) |
| `run-vertical-full.sh` | scaling and placement together |

The placement and joint experiments run every method twice, without (RAN-only)
and with vertical offloading. The scripts do everything for each method: clean
up the previous one, apply the manifests, set the `tc` delay, start the UEs, and
collect the data into `results/<campaign>/`.

Add `--plan-only DIR` to any script to only render the manifests without
touching the cluster. The manifests in `deploy/final/` come from that output.

## Applying a method by hand

`deploy/final/<experiment>/<method>/` has the same manifests the scripts apply,
numbered in apply order. Methods named `baseline` use the CPU HPA and/or the
default scheduler, `proposed` use the SLO-based HPA and/or the custom scheduler.
`-local` is RAN-only, `-vertical` is with vertical offloading.

For the vertical methods the offloader, the CN-MEC backend, and the Envoy
ingress have to be running first:

```bash
kubectl apply -f offloader/manifest.yaml
kubectl apply -f offloader/core-backend.yaml
kubectl apply -f offloader/envoy-ingress.yaml
kubectl -n placement port-forward svc/vertical-offloader-admin 18086:8086
```

Keep the 10 ms delay between nodes open in another terminal while testing:

```bash
.venv/bin/python deploy/final/tools/hold_tc_delay.py 10
```

Remove the previous method, then apply the new one. Example for the joint
experiment, SLO-based scaling + custom scheduler with vertical offloading:

```bash
APP=mec-placement-pedestrian-detection
kubectl -n services delete hpa/$APP-baseline hpa/$APP-proposed \
  deployment/$APP service/$APP deployment/$APP-anchor-gnb-1 \
  deployment/$APP-anchor-gnb-2 deployment/$APP-anchor-gnb-3 --ignore-not-found --wait=true
kubectl -n services wait --for=delete pod -l app=$APP

cd deploy/final/joint/proposed-vertical
kubectl apply -f 01-placement-configmap.yaml
kubectl -n placement rollout restart deployment/placement-controller
kubectl apply -f 02-adapter-configmap.yaml
kubectl -n placement rollout restart deployment/prometheus-adapter
kubectl apply -f 03-site-anchors.yaml
kubectl apply -f 04-workload.yaml
kubectl apply -f 05-hpa.yaml
```

Methods without the custom scheduler have no placement ConfigMap, and the
mobility experiment has no HPA, so just apply whatever files are in the folder
in order. For a vertical method, switch the offloader on after the Pods are
ready (the admin API uses the same token as the `ue-telemetry-token` Secret):

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"mode":"vertical"}' http://127.0.0.1:18086/mode
```

Then start the UEs on the UE host with the method's `ue-payload.json`. Set
`campaign` to a run name, and for RAN-only methods replace `NODEPORT` in
`site_urls` with the NodePort of the `mec-placement-pedestrian-detection`
Service (vertical methods already point to the Envoy NodePorts):

```bash
sudo -n .venv/bin/python -u -m experiments.campaign_ue run < ue-payload.json
```

## Results

`results/` has the data of the final runs used in the thesis:
`scaling/`, `mobility/`, and `joint/`, one folder per method inside each.
The main files per method:

- `requests.jsonl.gz`: every request sent by the UEs (response time, status,
  which Pod and node served it). Unzip with `gunzip -k` before using the scripts.
- `pods-by-ramp.csv`: Pods per node at the end of each phase
- `hpa-status.jsonl`: HPA metric and replica target over time
- `summary.csv`, `summary-sites.csv`: p90 and SLO violations per phase and per gNB
- `*-hpa.yaml`, `*-workload.yaml`: manifests applied for that method

Plots are in `results/<experiment>/plots/`.
