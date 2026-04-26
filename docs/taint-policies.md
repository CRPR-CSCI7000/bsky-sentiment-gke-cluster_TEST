# ML Taint Policies

`gke-cluster.py` now supports policy-driven ML taints for cluster creation.

## Policies

- `inference-strict` (default)
  - `workload-type=ml-inference:NoSchedule`
- `inference-preferred`
  - `workload-type=ml-inference:PreferNoSchedule`
- `legacy-compatible`
  - `dedicated=ml:NoSchedule`

## Commands

```bash
python gke-cluster.py taint-policies
python gke-cluster.py create --taint-policy inference-strict
python gke-cluster.py create --taint-policy legacy-compatible
```
