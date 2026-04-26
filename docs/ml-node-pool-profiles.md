# ML Node Pool Profiles

`gke-cluster.py` supports profile-driven ML pool sizing for create operations.

## Profiles

- `balanced` (default)
  - machine: `n2d-highcpu-4`
  - disk: `50Gi`
  - autoscaling max: `6`
- `cost-guarded`
  - machine: `n2d-highcpu-4`
  - disk: `40Gi`
  - autoscaling max: `4`
- `throughput`
  - machine: `n2d-highcpu-8`
  - disk: `80Gi`
  - autoscaling max: `8`

## Usage

```bash
python gke-cluster.py profiles
python gke-cluster.py create --name my-cluster --ml-profile balanced
python gke-cluster.py create --name my-cluster --ml-profile throughput
```
