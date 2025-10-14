# Metrics Server

[Metrics Server](https://github.com/kubernetes-sigs/metrics-server) collects resource usage metrics from Kubelets and
publishes them through the Kubernetes Metrics API. This data powers features such as `kubectl top`, the Horizontal Pod
Autoscaler, and the Vertical Pod Autoscaler.

More details can be found in [Core metrics pipeline documentation](https://kubernetes.io/docs/tasks/debug-application-cluster/resource-metrics-pipeline/).

## Troubleshooting

Upstream Metrics Server supports clusters up to 5,000 nodes. For larger clusters or very dense workloads, you may need
to tune the resource requests used by this addon. This manifest deploys the `addon-resizer` sidecar, which automatically
adjusts CPU and memory requests based on node count. To override the defaults, update the Metrics Server variables in
`cluster/gce/gci/configure-helper.sh`. See the upstream [Addon Resizer configuration guide](https://github.com/kubernetes/autoscaler/tree/master/addon-resizer#addon-resizer-configuration) and the Metrics Server README for additional guidance.

### Important notices

Decreasing resource requirements for cluster addons may cause system instability. The effects may include (but are not limited to):
  - Horizontal Pod Autoscaler not working
  - `kubectl top` not working (starting with Kubernetes 1.10)

Overwritten configuration persists through cluster updates, therefore may cause all effects above after a cluster update.
