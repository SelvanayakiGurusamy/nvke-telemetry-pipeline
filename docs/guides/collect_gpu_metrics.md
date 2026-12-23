# Collect GPU metrics

NKTP does not install a GPU exporter. It scrapes the one you run, such as DCGM
Exporter from the NVIDIA GPU Operator, through its `ServiceMonitor` or
`PodMonitor`. With the GPU Operator's default settings, NKTP needs no extra
configuration.

This guide lists what NKTP collects, how to connect DCGM Exporter and
NVSentinel, which GPU metrics to watch first, and how to check that they arrive.
The commands need `kubectl` access to the cluster.

> [!NOTE]
> This guide is for exploring the GPU metrics that NKTP collects. It is not a
> production-ready configuration of DCGM Exporter or NVSentinel. For production
> settings, follow the documentation of each component.

## What NKTP collects

A default installation collects these metrics on any cluster:

| Metrics | Source |
| --- | --- |
| Node CPU, memory, disk, and network | node exporter |
| Container CPU and memory, and kubelet health | [Kubelet and cAdvisor](configure_kubelet_metrics.md) |
| State of Kubernetes objects, including each node's GPU capacity | [kube-state-metrics](../components/kube_state_metrics.md) |
| Kubernetes control plane, where its endpoints are reachable | [Large-target metrics](../components/large_target_metrics.md) |
| Your services' own metrics | [`ServiceMonitor`, `PodMonitor`, or OTLP](send_telemetry.md) |

GPU clusters add two sources, which you install separately:

| Metrics | Source |
| --- | --- |
| GPU utilization, memory, temperature, power, and errors | DCGM Exporter |
| GPU health events, and node quarantine and draining | NVSentinel |

## Connect DCGM Exporter

### With the GPU Operator

The GPU Operator installs DCGM Exporter and, by default, a `ServiceMonitor` for
it. It creates the `ServiceMonitor` only if the cluster already has the
`ServiceMonitor` CRD, which NKTP installs by default. If the CRD is missing, the
operator skips the `ServiceMonitor` without reporting an error.

Check that it exists. Edit the namespace if yours differs:

```bash
GPU_OPERATOR_NAMESPACE=gpu-operator
kubectl -n "$GPU_OPERATOR_NAMESPACE" get servicemonitor nvidia-dcgm-exporter
```

If it is missing and you installed the GPU Operator before NKTP, restart the
operator so that it checks for the CRD again:

```bash
GPU_OPERATOR_NAMESPACE=gpu-operator
kubectl -n "$GPU_OPERATOR_NAMESPACE" rollout restart deployment/gpu-operator
```

If it is still missing, check that `dcgmExporter.serviceMonitor.enabled` is
`true` in the GPU Operator values.

### With another installation

If you run DCGM Exporter without the GPU Operator:

- Create a `ServiceMonitor` or `PodMonitor` for it. The DCGM Exporter Helm chart
  creates a `ServiceMonitor` by default.
- Keep `honorLabels: false`, so that labels match the ones described in
  [Find the workload using a GPU](#find-the-workload-using-a-gpu).
- Turn on Kubernetes pod mapping in the exporter, so that metrics name the pod
  using each GPU.

## Key GPU metrics

DCGM Exporter 4.9.0 renamed many metrics and changed some units. GPU Operator
v26.7.3 ships 4.9.0, and v26.7.2 ships 4.8.4. The metrics in this table are on by
default in both exporter versions:

| What it tells you | 4.9.0 and later | Before 4.9.0 |
| --- | --- | --- |
| Share of time the GPU was busy | `DCGM_FI_DEV_GPU_UTIL_RATIO` (0 to 1 for a GPU; can be above 1 for a pod) | `DCGM_FI_DEV_GPU_UTIL` (percent) |
| Share of time the graphics engine was active. Also reported for each MIG instance | `DCGM_FI_PROF_GR_ENGINE_UTIL_RATIO` (0 to 1) | `DCGM_FI_PROF_GR_ENGINE_ACTIVE` (0 to 1) |
| GPU memory in use | `DCGM_FI_DEV_FB_USED_BYTES` (bytes) | `DCGM_FI_DEV_FB_USED` (MiB) |
| GPU temperature | `DCGM_FI_DEV_GPU_TEMP_CELSIUS` (°C) | `DCGM_FI_DEV_GPU_TEMP` (°C) |
| Power draw | `DCGM_FI_DEV_BOARD_POWER_WATTS` (W) | `DCGM_FI_DEV_POWER_USAGE` (W) |
| Code of the last XID error, which the GPU driver reports for hardware and software faults | `DCGM_FI_DEV_XID_ERROR` | `DCGM_FI_DEV_XID_ERRORS` |
| Whether the GPU failed to remap faulty memory rows | `DCGM_FI_DEV_ROW_REMAP_FAILED` | `DCGM_FI_DEV_ROW_REMAP_FAILURE` |

To query clusters on either version, use the new name and fall back to the old
one, converting units where they differ. For example, GPU utilization in percent:

```promql
100 * DCGM_FI_DEV_GPU_UTIL_RATIO or DCGM_FI_DEV_GPU_UTIL
```

DCGM Exporter reports no GPU utilization for a GPU in MIG mode. Use the graphics
engine metric for MIG instances instead.

These are not all the metrics you receive: NKTP forwards whatever the exporter
exposes. To change the list, configure the exporter's metrics, not NKTP. The
[Cluster Availability reference dashboard](../../nktp/dashboards/README.md#examples-import-only)
also has thermal throttle and clock throttle panels. They query
`DCGM_FI_DEV_THERMAL_VIOLATION` and `DCGM_FI_DEV_CLOCK_THROTTLE_REASONS`, which
are not in the exporter's default list, so those panels are empty by default.

### GPU capacity

kube-state-metrics reports how many GPUs each node offers, even without DCGM
Exporter:

```promql
sum by (node) (kube_node_status_allocatable{resource="nvidia_com_gpu"})
```

MIG instances have their own resource names, such as `nvidia_com_mig_1g_10gb`.
With the `mixed` MIG strategy, a node whose GPUs are all partitioned reports `0`
for `nvidia_com_gpu`.

### Find the workload using a GPU

With `honorLabels: false`, the workload using the GPU is in the labels
`exported_namespace`, `exported_pod`, and `exported_container`. The labels
`namespace`, `pod`, and `container` describe the exporter itself. For example,
average GPU utilization for each workload pod, in percent:

```promql
avg by (exported_namespace, exported_pod) (
  100 * DCGM_FI_DEV_GPU_UTIL_RATIO{exported_pod!=""}
    or DCGM_FI_DEV_GPU_UTIL{exported_pod!=""}
)
```

From DCGM Exporter 4.9.0, a pod's GPU utilization and GPU memory series add up
the use of each process in the pod, under both the new and the old names. A
pod's utilization can therefore be above 100 percent, while a GPU's stays at or
below it.

## Connect NVSentinel

NVSentinel creates a `PodMonitor` by default (`podMonitor.enabled: true`), and
NKTP scrapes it without extra configuration. Metrics to start with:

| What it tells you | Metric |
| --- | --- |
| Active GPU health events, by severity | `dcgm_health_active_events` |
| XID errors found in the system log | `syslog_health_monitor_xid_errors_total` |
| Nodes cordoned because of a fault | `fault_quarantine_cordons_applied_total` |
| Events received for draining nodes | `node_drainer_events_received_total` |

See the [NVSentinel metrics reference](https://github.com/NVIDIA/NVSentinel/blob/v1.9.0/docs/METRICS.md)
for the rest. The [NVSentinel reference dashboard](../../nktp/dashboards/README.md#examples-import-only)
charts its latency, errors, and node draining.

## Check that GPU metrics arrive

Run this query in your metrics backend. It counts the GPUs that report a
temperature. For a GPU in MIG mode, exporters before 4.9.0 report one series for
each MIG instance, so the count is higher:

```promql
count(DCGM_FI_DEV_GPU_TEMP_CELSIUS or DCGM_FI_DEV_GPU_TEMP)
```

With the bundled LGTM backend, run it in Grafana under **Explore**. See
[Getting started](../getting-started.md) to open Grafana.

If the query returns nothing:

1. Check that DCGM Exporter pods are running and ready on the GPU nodes.
2. Check that the exporter has a `ServiceMonitor` or `PodMonitor`. See
   [Connect DCGM Exporter](#connect-dcgm-exporter).
3. Check that a node collector runs on each GPU node. Each one scrapes only the
   targets on its own node, so an exporter on a node without a collector is not
   scraped. Edit the namespace if yours differs:

   ```bash
   NKTP_NAMESPACE=nktp
   kubectl -n "$NKTP_NAMESPACE" get pods -o wide | grep nktp-daemonset-collector
   ```

4. If a NetworkPolicy guards the exporter, allow traffic from the NKTP
   namespace to its metrics port, `9400` by default.
