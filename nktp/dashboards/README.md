# NKTP Grafana dashboards

JSON Grafana dashboards shipped with the chart. The provisioned dashboards in
`default/` use the Classic JSON model. The import-only dashboards in `examples/`
use the V1 Resource model, with the dashboard under `spec`. Use Grafana 12.2 or
later when importing the examples.

**`default/`** is provisioned into the bundled LGTM Grafana when `otel-lgtm.enabled` is true (the chart default). Grafana reads them at pod start. Changing a default dashboard rolls the LGTM pod via a ConfigMap checksum. Disabling LGTM removes that provisioning.

**`examples/`** is not provisioned. Use these with your own Grafana.

## Import (your own Grafana)

1. Open Grafana → **Dashboards** → **Import**.
2. Upload the JSON file (or paste its contents).
3. Select a Prometheus datasource. Example dashboards declare an input named `DS_PROMETHEUS`.
4. Confirm the labels required by the dashboard you import. Most example queries use `k8s_cluster_name` (from the OpenTelemetry resource attribute `k8s.cluster.name`).

## Default (autoloaded into LGTM)

Each Collector has its own dashboard, tagged `nktp-collector`. They share one
layout: a **Pipeline** row with received, exported, failed and refused items
as totals for each signal the Collector handles, plus the 20 busiest replicas,
rows specific to that Collector, a **Queues and resources** row with the 20
largest replicas, and a **Self-telemetry sidecar** row that shows all three
signals. The **Collectors** dropdown in the top bar switches between
them. Queries select either the main Collector (`job="nktp-<name>"`) or its
sidecar (`job="nktp-<name>-sidecar"`), never both.

| File | Title | Description |
| --- | --- | --- |
| `default/nktp-dependencies.json` | NKTP Dependencies | Cluster-wide installation inventory for monitoring and OpenTelemetry CRDs, monitor resources, the resource metrics API, KSM, the Operator, exporters, and cert-manager. Includes API availability and optional workload readiness. |
| `default/nktp-health.json` | NKTP Health | Workload readiness, pipeline faults, queue pressure, diagnostic logs, and internal traces across all Collectors, with a separate row for the sidecars. |
| `default/nktp-daemonset.json` | NKTP DaemonSet | Node collector pipeline for all three signals per node, its Target Allocator, resources, and sidecar. |
| `default/nktp-watchdog.json` | NKTP Watchdog | Watchdog pipeline, its Target Allocator and the Operator scrape, resources, and sidecar. |
| `default/nktp-gateway-logs.json` | NKTP Logs Gateway | Logs gateway pipeline, resources, and sidecar. |
| `default/nktp-gateway-metrics.json` | NKTP Metrics Gateway | Metrics gateway pipeline, resources, and sidecar. |
| `default/nktp-gateway-traces.json` | NKTP Traces Gateway | Traces gateway pipeline, resources, and sidecar. |
| `default/nktp-cluster-events.json` | NKTP Cluster Events | Kubernetes Event reader pipeline, leader election, resources, and sidecar. |
| `default/nktp-large-target-metrics.json` | NKTP Large-target Metrics | Large-target pool pipeline, its Target Allocator, the largest targets, kube-state-metrics scrape health, resources, and sidecar. |
| `default/nktp-nodeless-metrics.json` | NKTP Nodeless Metrics | Nodeless pool pipeline, its Target Allocator, per-target health and Probe success, resources, and sidecar. |
| `default/nktp-operator.json` | NKTP Operator | OpenTelemetry Operator reconciliation, webhook HTTP traffic and process health. Requires scraped Operator metrics in the selected Prometheus datasource. |
| `default/otel-lgtm-health.json` | OTel LGTM Health | Bundled LGTM collector up, receive/export rates, memory, and exporter queue. |

## Examples (import only)

| File | Title | Description |
| --- | --- | --- |
| `examples/availability-per-cluster-reference.json` | Reference - Cluster Availability | Per-cluster capacity availability (GPUs, including MIG instances by profile) and service availability (Kubernetes API). Requires `k8s_cluster_name`. Extra installs: NVIDIA GPU Operator with DCGM Exporter (GPU panels read the metric names from before and after the DCGM Exporter 4.9.0 renames); NVSentinel Janitor. |
| `examples/etcd-reference.json` | Reference - etcd | etcd health, RPCs, storage, memory, and network traffic. Requires a Prometheus datasource that scrapes etcd; the cluster filter uses `k8s_cluster_name` when available. |
| `examples/kubernetes-health-reference.json` | Reference - Kubernetes Health | Cluster, control-plane, node, pod, and workload health. Requires `k8s_cluster_name`. |
| `examples/nvsentinel-latency-errors-reference.json` | Reference - NVSentinel Latency and Errors | NVSentinel latency, errors, deployment health, GPU health, node draining, MongoDB, and fault quarantine. Requires `k8s_cluster_name`. See https://github.com/NVIDIA/NVSentinel. |

## Dependency inventory

**NKTP Dependencies** is provisioned in bundled LGTM. A dedicated Collector
queries the Kubernetes API directly and sends the results to LGTM, so
installation status is available even when kube-state-metrics is unavailable.
The inventory Collector and its permissions are installed with bundled LGTM.
Select the cluster you want to inspect.

Presence and health are separate. CRD panels report whether the definition
exists; resource panels report whether at least one object exists cluster-wide,
not how many there are or whether a Collector scrapes them. The resource metrics
API panels check APIService registration and its `Available` condition, including
providers managed outside NKTP. KSM readiness shows individual central workloads
and the node-local DaemonSet rather than treating one healthy shard as a complete
installation.

Workload installation checks use these labels, regardless of namespace or Helm
release:

| Component | Selector |
| --- | --- |
| OpenTelemetry Operator | `app.kubernetes.io/name=opentelemetry-operator` |
| NKTP KSM | `app.kubernetes.io/component=kube-state-metrics` |
| External KSM | `app.kubernetes.io/name=kube-state-metrics` |
| Node Exporter | `app.kubernetes.io/name=node-exporter` or `app.kubernetes.io/name=prometheus-node-exporter` |
| Blackbox Exporter | `app.kubernetes.io/name=blackbox-exporter` or `app.kubernetes.io/name=prometheus-blackbox-exporter` |
| cert-manager | `app.kubernetes.io/name=cert-manager` |

For installations with different labels, edit the URL-encoded `labelSelector` in
`otel-lgtm.dependencyInventory.config.receivers.http_check/dependencies.targets`
and the matching dashboard query URL. **Absent** for a workload means no object matches its
configured selector. Optional readiness panels use workload-name patterns,
which can also be edited for nonstandard installations.

Only a successful inventory response or an HTTP 404 establishes presence or
absence. A valid empty list shows **Absent**. Malformed list responses, transport
failures, permission errors, server errors, missing telemetry, and stale checks
show **Unknown**. Body validation is accepted
only when its timestamp matches the current HTTP check; an older successful check
cannot hide a failed one. The dashboard shows current state using instant queries;
the time picker does not turn the stat panels into historical inventory.

The inventory Collector uses its own service account with read-only access to
workload and monitoring resources. List requests fetch at most one matching object.
