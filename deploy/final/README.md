# Rendered manifests

What the campaign runner applied for every method, rendered with `--plan-only`.
Files are numbered in apply order and `ue-payload.json` is the phase plan for
the UE host. See the main README for the commands.

| Folder | Methods |
|---|---|
| `scaling/` | `baseline` (CPU HPA), `proposed` (SLO-based HPA), all Pods on core-5g |
| `mobility/` | `baseline-*` (default scheduler), `proposed-*` (custom scheduler), 9 fixed replicas |
| `joint/` | `baseline-*` (CPU HPA + default scheduler), `proposed-*` (SLO-based HPA + custom scheduler) |

`-local` is RAN-only, `-vertical` is with vertical offloading.
