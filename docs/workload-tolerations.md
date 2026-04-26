# Workload Tolerations

Cluster creation defaults the ML pool taint to:

`workload-type=ml-inference:NoSchedule`

Workloads targeting the ML pool should include:

```yaml
tolerations:
  - key: "workload-type"
    operator: "Equal"
    value: "ml-inference"
    effect: "NoSchedule"
nodeSelector:
  cloud.google.com/gke-nodepool: ml-pool
```

To retain old behavior, create clusters with:

```bash
python gke-cluster.py create --taint-policy legacy-compatible
```
