# Scheduling Alignment Notes

The cluster create flow provisions the ML pool as:

- node pool name: `ml-inference-pool`
- taint: `dedicated=ml:NoSchedule`

Downstream workloads that target ML nodes should align both:

```yaml
nodeSelector:
  cloud.google.com/gke-nodepool: ml-inference-pool
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "ml"
    effect: "NoSchedule"
```

Use `python gke-cluster.py profiles` to view available ML pool capacity profiles.
