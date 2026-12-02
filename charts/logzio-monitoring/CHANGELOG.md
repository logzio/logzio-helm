# Changes by Version

<!-- next version -->
## 8.3.0
- Upgrade `logzio-fluentd` chart to `1.1.0`
  - Upgrade docker image to `1.6.1`.
    - Upgrade `fluent-plugin-logzio` to `0.2.3`.
    - Upgrade fluentd to `1.20.1` with Ruby `3.4.13`.
- Upgrade `logzio-k8s-events` chart to `3.1.0`
  - Upgrade `logzio-k8s-events` to `v1.1.0`
    - Look up related resources in indexed informer caches instead of listing the cluster on every event.
    - Report the related resources of deleted objects.
    - Count `envFrom` and `imagePullSecrets` as references to ConfigMaps and Secrets.
    - Hold events until all caches are synced, so their related resources are complete.
    - Cache only the fields of Pods needed to find related workloads.
    - Add the `/healthz` endpoint on `HEALTH_PORT`, healthy once every informer cache synced.
    - Upgrade `k8s.io/client-go` to `v0.37.3`.
  - Add a startup probe and a liveness probe on `/healthz`, so a container whose caches never sync is restarted.
  - Add `healthPort`, `startupProbe` and `livenessProbe` values.

## 8.2.0
- Upgrade `logzio-k8s-events` chart to `3.0.0`
  - **Breaking changes:**
    - `metadata.managedFields` is no longer shipped.
    - Masked values are hashed with HMAC-SHA256 instead of MD5.
    - Only a one-line summary of each event is printed to stdout.
  - Mask sensitive env var values and Secrets deleted while the watch was down.
  - Batch logs and set `@timestamp` to the time of the event.
  - Add `debug`, `sensitiveEnvNames`, `maskingHashKeySecret` and `envVars` settings.
- Upgrade `logzio-apm-collector` chart to `2.1.1`
  - Add span metrics dimensions `db.system.name`, `db.name`, `db.namespace`, `rpc.service`, `rpc.system` and `cloud.account.id`.
  - Add `transform/semconv` processor: when a span has only the new attribute name, copy it to the old one (`db.system.name` >> `db.system`, `db.namespace` >> `db.name`, `http.request.method` >> `http.method`, `http.response.status_code` >> `http.status_code`).
  - Service Graph names calls to services that don't send their own spans (AWS SDK, external HTTP, queues) instead of leaving them unnamed. Set via `virtual_node_peer_attributes`; database nodes keep being named after the database.
  - Service Graph now follows `spm.enabled` by default. `serviceGraph.enabled` defaults to empty; set it to `false` to keep it off with SPM on.

## 8.1.0
- Upgrade `logzio-k8s-telemetry` chart to `7.1.0`
  - Remove the `cluster-admin` ClusterRoleBinding in `standalone` mode.
  - Name the ClusterRole and ClusterRoleBinding after the release instead of `default`.

## 8.0.0
- **Breaking changes:**
  - Upgrade `logzio-k8s-telemetry` chart to `7.0.1`
    - Upgrade `otel/opentelemetry-collector-contrib` image to version `0.165.0`.
    - Remove traces and span metrics support, use `logzio-apm-collector` instead.
      - Remove `traces`, `spm`, `tracesConfig`, `spmForwarderConfig`, `spanMetricsAgregator`, `serviceGraph`, `spmImage`, `secrets.SamplingProbability` and `secrets.SamplingLatency`.
      - Remove the Jaeger and Zipkin ports and the `pprof` and `zpages` extensions.
    - Remove the SignalFx receiver (`signalFx.*` values and port `9943`), it was removed from the OpenTelemetry Collector. Send metrics over OTLP instead.
    - The collector's own `otelcol_*` metrics no longer have the `service_name`, `service_instance_id` and `service_version` labels.
    - Kubernetes object logs (`k8sObjectsConfig.enabled`) are now collected by a single-replica deployment instead of every collector pod.
    - Fix the `kubernetes-nodes` (kubelet) scrape job in `daemonset` mode, its node selector used `$KUBE_NODE_NAME` which isn't expanded by the collector, so no kubelet metrics were collected.
    - Limit the `kubernetes-cadvisor` scrape job in `daemonset` mode to the collector's own node, so each node's cAdvisor metrics are sent once instead of once per collector pod.
    - Fix the chart failing to render when `opencost.enabled=true`.
  - Upgrade `logzio-logs-collector` chart to `3.0.0`
    - Upgrade `otel/opentelemetry-collector-contrib` image to version `0.165.0`.
    - Remove the SignalFx receiver (`signalFx.*` values and port `9943`). Send logs over OTLP instead.
    - Rename the `container_image_tag` log field to `container_image_tags`. The field is now an array.
  - Upgrade `logzio-apm-collector` chart to `2.0.0`
    - Upgrade OpenTelemetry Collector from `0.133.0` to `0.165.0`.
    - Spans received over Zipkin now use the current semantic conventions:
      - `net.host.ip` >> `network.local.address`
      - `net.peer.ip` >> `network.peer.address`
      - `peer.service` >> `service.peer.name`
      - `otel.library.name` / `otel.library.version` >> `otel.scope.name` / `otel.scope.version`
      - `faas.id` >> `cloud.resource_id`

## 7.12.0
- Upgrade `logzio-trivy` chart to `1.2.0`
  - Upgrade Trivy-Operator version to `0.38.1`
  - Upgrade `trivy-to-logzio` image to `0.3.0`
      - Fix watch thread crashing on watch drop.
      - Fix error message when `ENV_ID` is missing
      - exit on startup when a required environment variable is missing.
      - Recover the watch when its resource version expires (HTTP 410).
      - Upgrade python version to `3.15.2`.
      - Upgrade dependencies
          - `kubernetes` to `37.0.1`
          - `urllib3` to `2.8.0`
- Upgrade `opentelemetry-operator` chart to `0.128.0`
  - **Upgrade note:** When `otel-operator.enabled=true`, upgrade with `--reset-then-reuse-values` instead of `--reuse-values`. `--reuse-values` keeps the previous operator chart's default `manager.featureGates`, which the new chart no longer accepts.

## 7.11.0
- Upgrade `logzio-k8s-telemetry` chart to `6.0.0`
  - **Breaking change:** Rework Windows node metrics collection so Windows metrics include node-level labels.
      - Windows metrics are now collected by a `windows_exporter` DaemonSet that runs directly on Windows nodes, replacing the previous reverse-proxy DaemonSet and SSH-based installer.
      - Requires Kubernetes `1.26+` with a `containerd` runtime. Windows node credentials are no longer needed.
      - Remove `secrets.windowsNodeUsername`, `secrets.windowsNodePassword`, `nginxWindowsImage`, `windowsExporterInstallerImage`, and `windowsExporterInstallerJob`. Add `windowsExporter` (image, port, collectors).
      - Some Windows metric names changed to match the current `windows_exporter`:
          - `windows_cs_physical_memory_bytes` >> `windows_memory_physical_total_bytes`
          - `windows_os_physical_memory_free_bytes` >> `windows_memory_available_bytes`
- Upgrade `obi` chart to `1.0.5`:
  - Upgrade OBI image `v0.3.0` >> `v0.10.0`
      - Fixes eBPF tracer load failures on newer kernels such as Kubernetes `1.36` on Amazon Linux 2023 (kernel `6.18`).
      - `telemetry.sdk.name` >> `telemetry.distro.name`.

## 7.10.6
- Upgrade `logzio-k8s-telemetry` chart to `5.9.6`
  - Drop Windows nodes from `cadvisor` scrape job to prevent failed scrape warnings on Linux collectors in mixed-OS clusters.

## 7.10.5
- Upgrade `logzio-k8s-telemetry` chart to `5.9.5`
  - Quote Windows exporter installer credentials in `secrets.yaml` to fix YAML parsing errors when values contain special characters.
  - Bump `logzio-windows-exporter-installer` image to `0.0.3`.
      - Bump `paramiko` from `~=2.9.1` to `~=3.5.1`.
  - Remove unused `MY_POD_IP`, `RELEASE_NAME` and `RELEASE_NS` environment variables from the pods.
  - Fix `CUSTOM_LOGS_ENDPOINT` environment variables injection in `standalone` mode, to not be dependent on `traces.enabled`.

## 7.10.4
- Upgrade `logzio-k8s-telemetry` chart to `5.9.4`
  - Add `kubernetes_node` label to the `windows-metrics` scrape job relabel configs.
  - Add missing `k8sObjectsConfig`, `opencost`, `signalFx`, and `carbon` config to Windows daemonset collector.

## 7.10.3
- Upgrade `logzio-k8s-telemetry` chart to `5.9.2`
  - Add `imagePullSecrets` support to the Windows exporter installer Job and CronJob for use with private container registries.
  - Bump `logzio-windows-exporter-installer` image to `0.0.2`.
    - Fix Windows exporter installer failing to connect to nodes on AKS due to DNS resolution errors. The installer now uses the node's InternalIP instead of hostname.
- Upgrade `opentelemetry-operator` chart to `~0.114.1`

## 7.10.2
- Upgrade `logzio-k8s-telemetry` chart to `5.9.1`
    - Fix a Helm templating issue when configuring the Windows metrics exporter.

## 7.10.1
- otel-operator:
  - Update opentelemetry-operator subchart `0.93.1` -> `0.102.0`
  - Use explicit `grpc` protocol for instrumentation export 
  - Disable logs exporter By default

## 7.10.0
- Add Windows node support for metrics and logs collection
  - New `global.windows.enabled` and `global.windows.version` settings
  - Upgrade `logzio-k8s-telemetry` chart to `5.9.0`
    - Windows DaemonSet with Windows-specific OTel collector configuration
  - Upgrade `logzio-logs-collector` chart to `2.4.0`
    - Windows DaemonSet for log collection from Windows nodes

## 7.9.3
- Upgrade `logzio-apm-collector` chart to `1.4.1`
  - Add span metrics attributes `http.method` , `http.status_code`

## 7.9.2
- Upgrade `obi` chart to `1.0.4`:
  - Removed `privileged: true`
  - Added `CAP_SYS_ADMIN`
  - Made `CAP_SYS_RESOURCE` optional (commented out by default) - only needed for kernels < 5.11
  - Added `CAP_NET_RAW`
  - Added `CAP_KILL`
  - Added default traces sampler 
  - Made ClusterRole rules fully configurable via `clusterRole.rules` in values.yaml
  - ConfigMaps read permissions to ClusterRole for cluster name detection 
  - Disable metrics export by default
  - Use pinned image version `v0.3.0`
## 7.9.1
- Upgrade `logzio-k8s-telemetry` chart to `5.8.1`
  - Fix custom tracing endpoint: `global.CustomTracingEndpoint` >> `global.customTracesEndpoint`
## 7.9.0
- Add `obi` (OpenTelemetry eBPF Instrumentation) as a subchart for zero-code auto-instrumentation

## 7.8.1
- Upgrade `logzio-k8s-telemetry` chart to `5.8.0`
  - Update `kube-state-metrics` chart from `4.24.0` -> `6.3.0`.
## 7.8.0
- Upgrade `logzio-logs-collector` chart to `2.3.0`
  - Support global setting for `nodeSelector` and `affinity`.
  - Upgrade `otel/opentelemetry-collector-contrib` image to version `0.133.0`.
- Upgrade `logzio-apm-collector` chart to `1.4.0`
  - Support global setting for `nodeSelector` and `affinity`.
  - Upgrade OpenTelemetry Collector from `0.129.0` to `0.133.0`.
- Upgrade `logzio-k8s-events` chart to `2.0.0`
  - Support global setting for `nodeSelector` and `affinity`.
  - **Breaking changes:**
    - Deprecate `nodeArchitectures` setting (can be configured directly under `affinity`).
- Upgrade `logzio-k8s-telemetry` chart to `5.7.0`
  - Support global setting for `nodeSelector` and `affinity`.
- Upgrade `logzio-trivy` chart to `1.1.0`
  - Support global setting for `nodeSelector` and `affinity`.
  - Upgrade Trivy-Operator version to `0.28.0`.
- Upgrade `opentelemetry-operator` chart to `~0.93.1`
## 7.7.0
- Upgrade `logzio-k8s-telemetry` chart to `5.5.1`
  - **Breaking change:** 
    - Upgrade OpenTelemetry collector image to v0.131.0
      - Update `kubernetes-nodes`, `cadvisor` & `kubelet` prometheus scrapes to use new metrics path.
        - Add `nodes/proxy` to cluster role rules.
## 7.6.1
- Upgrade `logzio-k8s-telemetry` chart to `5.5.1`
  - Add health check port
  - Fix custom logs endpoint
  - Add liveness and readiness probe configuration
  - Remove deprecated `logging` exporter
  - Add generation metrics to K8S filter list
## 7.6.0
- Upgrade `logzio-k8s-telemetry` chart to `5.5.0`
  - **Breaking change:** 
    - Default resource requests and limits for `standaloneCollector`,  `daemonsetCollector` &  `spanMetricsAgregator` are now empty by default and are configurable, only applies when explicitly set.
  - Add `priorityClassName` value.
  - Add `extraConfigMapMounts` value.
## 7.5.2
- Upgrade `logzio-k8s-telemetry` chart to `5.4.3`
  - Add `enableServiceLinks` flag to control loading of service environment variables.
## 7.5.1
- Upgrade `logzio-k8s-telemetry` chart to `5.4.2`
  - Disable k8s 360 environment variables if no filters are used.
  - Modify batch processor to be based on specific pipeline instead of base collector config
## 7.5.0
- Upgrade `logzio-k8s-telemetry` chart to `5.4.0`
  - Add SignalFx metrics support
  - Add Carbon metrics support
  - Add 'customLogsEndpoint' support
- Upgrade `logzio-logs-collector` chart to `2.2.1`
  - Add SignalFx logs support
- Upgrade `logzio-k8s-telemetry` chart to `5.4.0`
  - Add SignalFx metrics support
  - Add Carbon metrics support
  - Add 'customLogsEndpoint' support
- Upgrade `logzio-logs-collector` chart to `2.2.1`
  - Add SignalFx logs support
## 7.4.0
- Upgrade `logzio-k8s-telemetry` chart to `5.3.1`
- Upgrade `logzio-logs-collector` chart to `2.2.0`
- Upgrade `logzio-apm-collector` chart to `1.3.0`
- Add support for filter syntax (include/exclude) for metrics, logs, and traces in subcharts (logzio-k8s-telemetry, logzio-logs-collector, logzio-apm-collector).
  - Allows advanced filtering using `filters` key in values.yaml or via --set flags.

## 7.3.2
- Upgrade `opentelemetry-operator` chart to `~0.90.4`
- Change Java instrumentation default endpoint to `otlp/grpc` instead of `otlp/http` for compatibility with the Java instrumentation version used by the Operator
- Upgrade `logzio-apm-collector` chart to `1.2.4`
  - Resolve resource detection installation error when only traces is enabled.
  - Upgrade OpenTelemetry Collector from `0.123.0` to `0.129.0`
    - `logzioexporter` now exports logs and traces in `otlp` format.

## 7.3.1
- Upgrade `logzio-k8s-telemetry` chart to `5.2.1`
  - Fix Pod disruption budget selector label for SPM collector (Contributed by @jod972)
  - Add PriorityClassName for SPM collector (Contributed by @jod972)
  - Add Replica Count for traces & SPM collectors
- Upgrade `logzio-logs-collector` chart to `2.1.0`
  - **Breaking changes**
    - Upgrade `otel/opentelemetry-collector-contrib` image to version `0.127.0`
      - The `time` attribute is no longer present as field in the log record. The log timestamp is now only available under `@timestamp` in Logz.io.  

## 7.3.0
- Upgrade `logzio-apm-collector` chart to `1.2.3`
  - Add support for auto resource detection with `distribution` and `resourceDetection.enabled` flags.
  - Upgrade OpenTelemetry Collector from `0.119.0` to `0.123.0`
  - Expose collector metrics port by default
- Upgrade `logzio-logs-collector` chart to `2.0.2`
  - Add support for auto resource detection with `distribution` and `resourceDetection.enabled` flags.
- Upgrade `logzio-k8s-telemetry` chart to `5.2.0`
  - Expose collector metrics port by default
  - Add `podDisruptionBudget` (Contributed by @jod972)
  - Add `topologySpreadConstraints` (Contributed by @jod972)
  - Add support for auto resource detection with `distribution` and `resourceDetection.enabled` flags.
- Update Operator await job to dynamically determine the webhook path based on the release namespace and chart name.

## 7.2.0
- Upgrade `logzio-k8s-telemetry` chart to `5.1.0`
  - Respect metric filters in `prometheus/kubelet` scrape endpoint
- Upgrade `opentelemetry-operator` chart to `~0.86.2`

## 7.1.3
- All subcharts now support `global.tolerations`
  - Upgrade `logzio-fluentd` chart to `1.0.2`
  - Upgrade `logzio-k8s-telemetry` chart to `5.0.4`
  - Upgrade `logzio-logs-collector` chart to `2.0.1`
  - Upgrade `logzio-apm-collector` chart to `1.2.1`
  - Upgrade `logzio-trivy` chart to `1.0.1`
- Upgrade `logzio-k8s-events` chart to `1.0.1`
  - Added support for `tolerations` and `global.tolerations`

## 7.1.2
- Upgrade `opentelemetry-operator` chart to `~0.82.0`
  - Resolve errors regarding `ServiceMonitor` and `PodMonitor` resources which are not utilized by this chart.
- Upgrade `logzio-fluentd` chart to `1.0.1`
  - Upgrade ARM and AMD fluentd image version to `v1.18.0-debian-logzio-amd64-1.3` and `v1.18.0-debian-logzio-arm64-1.3`

## 7.1.1
- Upgrade `opentelemetry-operator` chart to `~0.81.1`
- Explicitly specified the API group when applying the `instrumentation` resource to prevent conflicts in clusters that have multiple `Instrumentation` CRDs from different API groups

## 7.1.0
- Add option to enable OpenTelemetry Operator for auto-instrumentation of the cluster applications.
  - Included `opentelemetry-operator` chart in version `~0.79.0`
  - Allow customization of propagators, sampler, data type to collect and libraries to enable.

## 7.0.3
- Upgrade `logzio-telemetry` chart to `v5.0.3`
  - Exposed span metrics collector service port for `thrift_binary` jaeger receiver

## 7.0.2
- Upgrade `logzio-telemetry` chart to `v5.0.2`
  - Exposed collector service port for `thrift_binary` jaeger receiver

## 7.0.1
- Upgrade `logzio-telemetry` chart to `v5.0.1`
  - Add `otlp` receivers to the metrics pipeline.

## 7.0.0
- **Breaking changes:**
  - To reduce token duplication in `logzio-monitoring` installation command, secret values have been centralized under `global`.
    - Upgrade `logzio-logs-collector` chart to `2.0.0`
      - `secrets.secretParam` >> `global.secretParam`
      - `secrets.customEndpoint` >> `global.customLogsEndpoint`
      - K8s secret resource configuration has been renamed `secrets` >> `secret`
    - Upgrade `logzio-fluentd` chart to `1.0.0`
      - `secrets.logzioShippingToken` >> `global.logzioLogsToken`
      - `secrets.logzioListener` >> `global.logzioRegion`
      - `secrets.customEndpoint` >> `global.customLogsEndpoint`
      - `env_id` >> `global.env_id`
      - K8s secret resource configuration has been renamed 
        - `secrets` >> `secret`
        - `secretName` >> `secret.name`
    - Upgrade `logzio-k8s-telemetry` chart to `5.0.0`
      - `secrets.MetricsToken` >> `global.logzioMetricsToken`
      - `secrets.TracesToken` >> `global.logzioTracesToken`
      - `secrets.SpmToken` >> `global.logzioSpmToken`
      - `secrets.k8sObjectsLogsToken` >> `global.logzioLogsToken`
      - `secrets.env_id` >> `global.env_id`
      - `secrets.LogzioRegion` >> `global.logzioRegion`
      - `secrets.CustomTracingEndpoint` >> `global.customTracesEndpoint`
      - Deprecate `secrets.p8s_logzio_name` and `secrets.ListenerHost`
    - Upgrade `logzio-trivy` chart to `1.0.0`
      - `secrets.logzioShippingToken` >> `global.logzioLogsToken`
      - `secrets.logzioListener` >> `global.logzioRegion`
      - `env_id` >> `global.env_id`
      - K8s secret resource configuration has been renamed `secrets` >> `secret`
    - Upgrade `logzio-k8s-events` chart to `1.0.0`
      - `secrets.logzioShippingToken` >> `global.logzioLogsToken`
      - `secrets.logzioListener` >> `global.logzioRegion`
      - `secrets.env_id` >> `global.env_id`
      - `secrets.customListener` >> `global.customLogsEndpoint`
      - K8s secret resource configuration has been renamed
        - `secrets` >> `secret`
        - `secretName` >> `secret.name`
- **New features:**
  - Add `logzio-apm-collector` chart `1.2.0` as part of transition to replace `logzio-k8s-telemetry` for improved load distribute in large clusters.
    - Deprecate `jaeger` receivers
    - New `otelLogLevel` flag to easily change the OTEL Collector logging level
    - Upgrade `otel/opentelemetry-collector-contrib` image to `v.0.119.0`
  - Upgrade `logzio-logs-collector` chart to `2.0.0`
    - Upgrade `otel/opentelemetry-collector-contrib` image to `v.0.109.0`

## 6.2.6
- Upgrade `logzio-telemetry` chart to `v4.3.2`
	- Add `prometheus/kubelet` metrics receiver

## 6.2.5
- Upgrade `logzio-fluentd` chart to `v0.30.6`
    - Upgrade fluentd version to `1.18.0`

## 6.2.4
- Upgrade `logzio-trivy` chart to `v0.3.6`
    - Fix `tolerations` value 

## 6.2.3
- Upgrade `logzio-k8s-events` chart to `v0.0.8`
  - Upgrade `logzio-k8s-events` image to v`0.0.4`
    - Upgrade GoLang version to `v1.23.0`
    - Upgrade `github.com/logzio/logzio-go` to `v1.0.9`
    - Upgrade GoLang docker image to `golang:1.23.0-alpine3.20`

## 6.2.2
- Upgrade `logzio-telemetry` chart to `v4.3.0`
  - Set `servicegraph` connector, `metrics_flush_interval` setting to `60s` to reduce outgoing connections

## 6.2.1
	- Upgrade `logzio-telemetry` chart to `v4.2.9`
		- Add batch processor to the SPM pipeline, to reduce stress and increase efficiency.

## 6.2.0
	- Upgrade `logzio-logs-collector` chart to `v1.1.0`
		- Simplified user experience for independently managing logzio secrets.

## 6.1.6
	- Upgrade `logzio-fluentd` chart to `v0.30.5`
		- Upgrade fluentd version to `1.17.1`

## 6.1.5
	- Upgrade `logzio-trivy` chart to `v0.3.5`
		- Added `affinity` ,`nodeSelector` and `tolerations` to the deployment.

## 6.1.4
	- Upgrade `logzio-fluentd` chart to `v0.30.4`
		- Fix `nodeSelector` indentation

## 6.1.3
	- Upgrade `logzio-fluentd` chart to `v0.30.3`
		- Resolve `nodeSelector` bug

## 6.1.2
- Upgrade `logzio-k8s-events` chart to `v0.0.7`
	- Remove default resources `limits`
- Upgrade `logzio-k8s-telemetry` chart to `v4.2.8`
	- Upgrade `otel/opentelemetry-collector-contrib` image to `v0.108.0`
	- Remove default resources `limits`
- Upgrade `logzio-fluentd` chart to `v0.30.2`
	- Remove default resources `limits`

## 6.1.1
- Upgrade `logzio-trivy` chart to `v0.3.4`
  - Bump Trivy-Operator version to `0.24.1`.

## 6.1.0
- Upgrade `logzio-logs-collector` chart to `v1.0.9`
  - EKS fargate Breaking changes:
    - Add nest filters to remove dots from kubernetes metadata keys. 
    - Changes in fields names:
      - `kubernetes.*` -> `kubernetes_*`
      - `kubernetes.labels.*` -> `kubernetes_labels_*`
      - `kubernetes.annotations.*` -> `kubernetes_annotations_*`

## 6.0.9
- Upgrade `logzio-logs-collector` chart to `v1.0.8`
  - Bug-fix: Remove comment from `_helpers.tpl` template that breaks `aws-logging` configmap

## 6.0.8
- Upgrade `logzio-logs-collector` chart to `v1.0.7`
  - Upgrade `otel/opentelemetry-collector-contrib` image to v0.107.0
    - Adjusted health check extension endpoint
  - In case `json_parser` fails, send the log anyway and print the error only in debug mode.

## 6.0.7
- Upgrade `logzio-logs-collector` chart to `v1.0.6`
	- Added `varlogcontainers` volume and volume mounts
	- Added new `container` operator instead of complex operator sequence
	- Remove default resources `limits`
	- Add default resources `requests`
- Upgrade `logzio-k8s-events` chart to `v0.0.6`
  - Upgrade `logzio-k8s-events` to `v0.0.3`
    - Upgrade GoLang version to `v1.22.3`
    - Upgrade docker image to `alpine:3.20`
    - Upgrade GoLang docker image to `golang:1.22.3-alpine3.20`
- Upgrade `logzio-trivy` chart to `0.3.3`
	- Upgrade to image `logzio/trivy-to-logzio:0.3.3`.
	  - Upgrade python version to 3.12.5.
	  - Re-build image to include the latest version of git(CVE-2024-32002).
	- Bump Trivy-Operator chart version to `0.24.0`.

## 6.0.6
- Upgrade `logzio-k8s-telemetry` chart to `v4.2.7`
  - Fix `cluster-admin` cluster role binding creation condition

## 6.0.5
- Upgrade `logzio-k8s-telemetry` chart to `v4.2.6`
  - Upgrade `otel/opentelemetry-collector-contrib` image to `v0.103.0`
	- Fix standalone self metrics collection for EKS Fargate
- Upgrade `logzio-logs-collector` chart to `v1.0.5`
  - Upgrade `otel/opentelemetry-collector-contrib` image to `v0.103.0`
- Upgrade `logzio-fluentd` chart to `v0.30.1`
  - Handle empty etcd `log` field, populated based on `message` field.		

## 6.0.4
- Upgrade `logzio-k8s-telemetry` chart to `4.2.5`
  - Added 'user-agent' header for telemetry data.
- Upgrade `logzio-trivy` chart to `0.3.2`
  - Added 'user-agent' header for telemetry data.

## 6.0.3
- Upgrade `logzio-k8s-events` chart to `0.0.5`
  - Bugfix/ Remove the duplicate label `app.kubernetes.io/managed-by` @philwelz

## 6.0.2
- Upgrade `logzio-k8s-telemetry` chart to `v4.2.4`
  - Upgrade `otel/opentelemetry-collector-contrib` image to `v0.102.1`

## 6.0.1
- Upgrade `logzio-logs-collector` chart to v1.0.4
  - Add standalone deployment mode
  - Rename `LogzioRegion` to camelCase - `logzioRegion`
  - Add user-agent header

## 6.0.0
- **Breaking changes**:
	- Make `logzio-logs-collector` default subchart for logging instead of `logzio-fluentd`


<details>
<summary markdown="span"> Expand to check old versions </summary>



## 5.3.6
- Upgrade `logzio-k8s-telemetry` version to `4.2.3`:
	- Disable Kubernetes objects receiver by default.

## 5.3.5
- Upgrade `logzio-k8s-telemetry` version to `4.2.2`:
	- Fix missing `logzio-k8s-objects-logs-token` key from secret.

## 5.3.4
- Upgrade `logzio-k8s-telemetry` version to `4.2.1`:
	- Filter in `container_cpu_cfs_throttled_seconds_total` and `kube_pod_container_info` metrics.

## 5.3.3
- Upgrade `logzio-logs-collector` version to `1.0.3`:
	- Replace dots `.` with underscores `_` in log attributes keys:
    - Added `transform/dedot` proccesor. 
    - Edited `k8sattributes`, `transform/log_type`, `transform/log_level` proccesors.

## 5.3.2
- Upgrade `logzio-fluentd` to version `0.30.0`
	- Upgrade fluentd version to `1.16.5`

## 5.3.1
- Upgrade `logzio-logs-collector` version to `1.0.2`:
  - Refactor templates function names, to avoid conflicts with other charts templates

## 5.3.0
- Add `logzio-logs-collector.enabled` + `fluentd.enabled` values
- Upgrade `logzio-k8s-telemetry` to `4.2.0`:
  - Upgraded opentelemetry-collector-contrib image to v0.97.0
  - Added Kubernetes objects receiver
  - Removed servicegraph connector from span metrics configuration
  - Allow env_id & p8s_logzio_name non string values
- Upgrade `logzio-logs-collector` version to `1.0.1`:
  - Create NOTES.txt for Helm install notes
	- Enhanced env_id handling to support both numeric and string formats
  - Change default log type
	- Update multiline parsing and error detection
	- Update error detection in logs
- Upgrade `logzio-fluentd` to `0.29.2`:
  - Enhanced env_id handling to support both numeric and string formats
- Upgrade `logzio-trivy` to `0.4.0`:
  - Enhanced env_id handling to support both numeric and string formats
- Upgrade `logzio-k8s-events` to `0.0.4`:
  - Enhanced env_id handling to support both numeric and string formats

## 5.2.5
- **Depreciation notice** `logzio-fluentd` chart will be disabled by default in favour of `logzio-logs-collector` for log collection in upcoming releases.
	- Added `logzio-logs-collector` version `1.0.0`:
  - otel collector daemonset designed and configured to function as log collection agent
  - eks fargate support
  - adds logzio required fields (`log_level`, `type`, `env_id` and more)
  - `enabled` value to enable/disable deployment from parent charts
	- Upgrade `logzio-fluentd` to `0.29.1`:
  - Added `enabled` value, to conditianly control the deployment of this chart by a parent chart.
  - Added `daemonset.LogFileRefreshInterval` and `windowsDaemonset.LogFileRefreshInterval` values, to control list of watched log files refresh interval.

## 5.2.4
- Update `logzio-k8s-telemetry` sub chart version to `4.1.3`

## 5.2.3
- Upgrade `logzio-k8s-telemetry` to `4.1.3`:
	- Removed unused prometheus receiver
	- Divide metrics and labels renames to separate processors
	- Disable metric suffix from prometheus exporter
		- Resolves latency metric rename

## 5.2.2
- Upgrade `logzio-k8s-telemetry` to `4.1.2`:
  - Upgrade `.values.spmImage.tag` `0.80` -> `0.97`
    - Add `metrics_expiration` to span metrics configuration, to prevent sending expired time series
    - Add `resource_metrics_key_attributes` to span metrics configuration, to prevent value fluctuation of counter metrics when resource attributes change.
  - Include collector log level configuration in individual components (standalone, daemonset, spanmetrics).

## 5.2.1
- Upgrade `logzio-k8s-telemetry` to `4.1.1`:
		- Fixed bug with cAdvisor metrics filter.

## 5.2.0
- Upgrade `logzio-k8s-telemetry` to `4.1.0`:
		- Upgraded prometheus-node-exporter version to `4.29.0`
		- Fixed bug with AKS metrics filter
		- Remove unified_status_code label from SPM

## 5.1.0
- Upgrade `logzio-fluentd` -> `0.29.0`:
  - EKS Fargate logging: Send logs to port `8070` in logzio listener (instead of port `5050`)

## 5.0.1
- Upgrade `logzio-fluentd` to `0.28.1`:
		- Added `windowsDaemonset.enabled` customization.

## 5.0.0
- Upgrade `logzio-k8s-telemetry` to `4.0.0`:
		- **BREAKING CHANGES**:
			- Removed the `kubernetes-360-metrics` key from the `logzio-secret`.
				- Populate the pods containers `K8S_360_METRICS` environment variable directly using the opentelemetry-collector.k8s360 definition to inherit the list from values file instead.
		- Added `logzio_app` label with `kubernetes360` value to cadvisor metrics pipeline to avoid dropping specific metrics by matching the k8s 360 filter.

## 4.0.0
- Upgrade `logzio-k8s-telemetry` to `3.0.0`:
		- Updated K360 metrics list in `secrets.yaml` - now created dynamically from OOB filters.
		- Added `job_dummy` relabel and processor - Fixing an issue where duplicate metrics were being sent if the metrics were not in the `K8S_360_METRICS` environment variable.
		- Use attributes processor to create the `unified_status_code` dimension as it supports connectors.


<details>
<summary markdown="span"> Expand to check old versions </summary>


## 3.5.0
- Upgrade `logzio-fluentd` to `0.28.0`:
  - Added `daemonset.initContainerSecurityContext` customization.
  - Added `daemonset.updateStrategy` customization.

## 3.4.0
- Upgrade `logzio-fluentd` to `0.27.0`:
		- Added `daemonset.podSecurityContext`, `daemonset.securityContext` customization.

## 3.3.0
- Upgrade `logzio-k8s-telemetry` to `2.2.0`:
		- Upgraded SPM collector image to version `0.80.0`.
		- Added service graph connector metrics.
			- `serviceGraph.enabled` option.
		- Refactored span metrics processor to a connector.
			- Added metrics transform processor to modify the data for Logz.io backwards compatibility.

## 3.2.0
- Upgrade `logzio-k8s-telemetry` to `2.1.0`:
		- Update SPM labels
			- Add `rpc_grpc_status_code` dimension
			- Add `unified_status_code` dimension
				- Takes value of `rpc_grpc_status_code` / `http_status_code`
		- Add `containerSecurityContext` configuration option for container based policies. 

## 3.1.0
- Upgrade `logzio-fluentd` to `0.26.0`:
		- Bump docker image to `1.5.1`.
	  	- Add the ability to configure pos file for containers logs.

## 3.0.0
- Upgrade `logzio-k8s-telemetry` to `2.0.0`:
		- Upgrade sub charts to their latest versions.
			- `kube-state-metrics` to `4.24.0`
			- Upgraded horizontal pod autoscaler API group version.
			- `prometheus-node-exporter` to `4.23.2`
			- `prometheus-pushgateway` to `2.4.2`
		- Secrets resource name is now changeable via `secrets.name` in `values.yaml`.
		- Fix sub charts conditional installation. 
		- Add conditional creation of `CustomTracingEndpoint` secret key. 

## 2.0.0
- Add `logzio-k8s-events` sub chart version `0.0.3`:
		- Sends Kubernetes deploy events logs.

## 1.8.0
- Upgrade `logzio-k8s-telemetry` to `1.3.0`:
	- Upgraded horizontal pod autoscaler API group version.
	- Remove replicasCount from daemonset.

## 1.7.0
- Upgrade `logzio-fluentd` to `0.25.0`:
  - Add parameter `isPrivileged` to allow running Daemonset with priviliged security context.
  - **Bug fix**: Fix template for `fluentd.serviceAccount`, and fix use of template in service account.

## 1.6.0
- Upgrade `logzio-k8s-telemetry` to `1.2.0`:
	  - Upgraded collector image to `0.80.0`.
	  - Changed condition to filter duplicate metrics collected by daemonset collector.

## 1.5.0
- Upgrade `logzio-fluentd` to `0.24.0`:
		- Add parameter `configmap.customFilterAfter` that allows adding filters AFTER built-in filter configuration.
 	- Added `daemonset.init.containerImage` customization.
 	- Added fluentd image for windows server 2022.

## 1.4.0
- Upgrage `logzio-fluentd` to `0.23.0`:
		- Allow filtering logs by log level with `logLevelFilter`.
- Upgrade `logzio-trivy` to `0.3.0`:
		- Upgrade to Trivy-Operator 0.15.1.

## 1.3.0
- Add the ability to send logs and traces to custom endpoints:
  - logzio-k8s-telemetry: Added `secrets.CustomTracingEndpoint` value
  - fluentd: Added `secrets.customEndpoint` value

## 1.2.3
- Fixed an issue when enabling dropKubeSystem filter where namespace label values were not filtered.

## 1.2.2
- Rename `spm` k8s metadata fields- 

## 1.2.1
- Fixed `spm` service component name
- Add `spm` cloud metadata
- Rename `spm` k8s metadata fields- 

## 1.2.0
	- Add `ezkonnect` chart as a dependency

## 1.1.0
- Upgrade `logzio-fluentd` to `0.21.0`:
		- Upgrade fluentd to `1.16`.
		- Upgrade gem `fluent-plugin-logzio` to `0.2.2`:
			- Do not retry on 400 and 401. For 400 - try to fix log and resend.
			- Generate a metric (`logzio_status_codes`) for response codes from Logz.io.

## 1.0.0
- Upgrade `logzio-k8s-telemetry` to `1.0.0`:
	- Fixed an issue where when enabling `enableMetricsFilter.kubeSystem` installation failes.
- **BREAKING CHANGES**:
  - Rename `enableMetricsFilter.kubeSystem` to `enableMetricsFilter.dropKubeSystem`, in order to avoid confusion between functionality of filters.

## 0.7.1
- Upgrade `logzio-k8s-telemetry` to `0.2.1`:
	- Rename k8s attributes for traces pipeline.
	- SPM: add dimension `http.status_code`.

## 0.7.0
- Upgrade `logzio-k8s-telemetry` to `0.2.0`:
		- **BREAKING CHANGES**:
 			- Added `applicationMetrics.enabled` value (defaults to `false`)
		- Added resourcedetection processor, span dimensions.

## 0.6.0
- Upgrade `logzio-k8s-telemetry` to `0.1.0`:
		- **BREAKING CHANGES**:
			- Split prometheus scrape jobs to separate pipelines:
				- Infrastrucutre: includes kubernetes-service-endpoints, windows-metrics, collector-metrics & cadvisor jobs.
				- Applications: includes applications jobs
			- Improved prometheus filters mechanism:
			- Users can now easily add custom filters for metrics, namesapces & services
			using `prometheusFilters` in `logzio-k8s-telemetry` `values.yaml`. For more information view [Adding additional filters](https://github.com/logzio/logzio-helm/tree/master/charts/logzio-telemetry#adding-addiotional-filters-for-metrics-scraping) 
			- Added spot labels for kube-state-metrics.

## 0.5.8
- Upgrade `logzio-fluentd` Chart to `0.20.3`:
	 - Added `logz.io/application_type` annotation detection. 

## 0.5.7
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.29`:
  - Upgrade traces and metrics otel image `0.70.0` -> `0.78.0`
  - Upgrade spm image `0.70.0` -> `0.73.0`
  - Added values for seprate spm image

## 0.5.6
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.28`:
	- Change default metrics scrape and export values to handle more cases
  - Reorder processors
  - Remove the memory_limiter processor

## 0.5.5
- Upgrade `logzio-fluentd` Chart to `0.20.2`:
		- Use fluentd's retry instead of retry in code (raise exception on non-2xx response).

## 0.5.4
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.27`:
		- Removed duplicate `prometheus.io/scrape` annotation from `kube-state-metrics`(@dlip)

## 0.5.3
- Upgrade `logzio-trivy` Chart to `0.2.1`:
		- Default to disable unused reports (config audit, rbac assessment, infra assessment, cluster compliance).
		- Bump Trivy-Operator version to 0.13.1.
		- Bump logzio-trivy version to 0.2.1.

## 0.5.2
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.26`:
		- Added `applications` scrape job for `daemonset` collector mode.
  - Added `secrets.enabled` value.
- Upgrade `logzio-fluentd` Chart to `0.20.1`:
		- Added log level detection for fargate log router.
  - Remove `namespace` value, replaced by `Realese.namespace` in all templates

## 0.5.1
- Upgrade `logzio-trivy` Chart to `0.2.0`:
		- Watch for creation/modification of reports.

## 0.5.0
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.25`:
		- Added affinity selector to the collector daemonset deployment.
		- Improved namings of collector pods.
		- Added opencost conditions.
	- Added Opencost - controlled with `finops.enabled` flag.

## 0.4.0
- Upgrade `logzio-trivy` Chart to `0.1.0`:
		- **Breaking changes:**
			- Deprecation of CronJob, using Deployment instead.
			- Scanning for reports will occur once upon container deployment, then once a day at the scheduled time.
			- Not using cron expressions anymore. Instead, set a time for the daily run in form of HH:MM.

## 0.3.0
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.24`:
	- **breaking changes:** Changes default collector mode to `daemonset`:
    - Controlled using the `logzio-k8s-telemetry.collector.mode` value - supports `daemonset` and `standalone`.
  - Increased memory and cpu limits for the collector pods, to `1024Mi` and `512m`.


## 0.2.1
- Upgrade `logzio-trivy` Chart to `0.0.2`:
		- Bug fix for cron expression.

## 0.2.0
- Add `logzio-trivy` Chart to scan for security risks on cluster, and send reports to Logz.io.

## 0.1.25
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.23`:
		- Updated metrics filter.

## 0.1.24
- Upgrade `logzio-fluentd` Chart to `0.20.0`:
		- Added support for fluentd monitoring for windows pods.

## 0.1.23
- Upgrade `logzio-fluentd` Chart to `0.19.0`:
		- Added support for fluentd monitoring for arm and amd pods.

## 0.1.22
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.22`:
  - **breaking changes:** Add separate span metrics component that includes the following resources:
    - `deployment-spm.yaml`
    - `service-spm.yaml`
    - `configmap-spm.yaml`
  - Updated collector image -> `0.70.0`

## 0.1.21
- Upgrade `logzio-fluentd` Chart to `0.18.0`:
		- Added `warn` log level detection.

## 0.1.20
- Upgrade `logzio-fluentd` Chart to `0.17.0`:
		- Add `secrets.enabled` to control secret creation and management.


## 0.1.19
- Upgrade `logzio-fluentd` Chart to `0.16.0`:
	  - Increased memory and cpu requests.

## 0.1.18
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.21`:
	  - Updated collector image - fixing memory leak crash
- Upgrade `logzio-fluentd` Chart to `0.15.0`:
	  - Added dedot processor - replacing `.` with `_` in log fields


## 0.1.17
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.20`:
	  - Change the default port for node exporter `9100` -> `9101` to avoid pods stocking on pending state if a user has `node-exporter` daemon set deployed on the cluster
	  - Update otel `0.64.0` -> `0.66.0` 
	  - Add `logzio_agent_version` label
	  - Add `logz.io/app=kubertneters360` annotation to `Kube-state-metrics` and `node-exporter` 
	  - Add `filter/kubernetes360` processor for metrics, to avoid duplicated metrics if a user has `Kube-state-metrics` or `node-exporter` deployed on the cluster

## 0.1.16
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.19`:
	  - Drop metrics from `kube-system` namespace

## 0.1.15
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.18`:
	  - Add `kube_pod_container_status_terminated_reason` `kube_node_labels` metrics to filters

## 0.1.14
- Upgrade `logzio-fluentd` Chart to `0.14.0`:
	   - Fix typo in `fargateLogRouter`

## 0.1.13
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.17`:
	  - Add `kube_pod_container_status_waiting_reason` metric to filters

## 0.1.12
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.16`:
	  - Add `kube_deployment_labels` `node_memory_Buffers_bytes` `node_memory_Cached_bytes` metrics to filters

## 0.1.11
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.15`:
	  - Add `applications` job
    - Add `collector-metrics` job
    - Replace `$` -> `$$` to escape special char
    - Upgrade otel image `0.60.0`-> `0.64.0`
    - Add `k8s 360` metrics to filters

## 0.1.10
- Upgrade `logzio-fluentd` Chart to `0.13.0`.

## 0.1.9
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.14`.

## 0.1.8
- Upgrade `logzio-fluentd` Chart to `0.0.12`.

## 0.1.7
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.13`.

## 0.1.6
- Upgrade `logzio-fluentd` Chart to `0.11.0`.

## 0.1.5
- Upgrade `logzio-fluentd` Chart to `0.10.0`.


## 0.1.4
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.8`.
- Upgrade `logzio-fluentd` Chart to `0.9.0`.


## 0.1.3
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.6`.
- Upgrade `logzio-fluentd` Chart to `0.8.0`.


## 0.1.2
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.4`.
- Upgrade `logzio-fluentd` Chart to `0.6.1`.

## 0.1.1
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.3`.

## 0.1.0
- Add support for fargate logging
- Upgrade `logzio-fluentd` Chart to `0.5.0`.
- Upgrade `logzio-k8s-telemetry` Chart to `0.0.2`.

## 0.0.3
- Upgrade `logzio-fluentd` Chart to `0.4.1`.

## 0.0.2
- Upgrade `logzio-fluentd` Chart to `0.4.0`.
- Set default logs type to `agent-k8s`.

## 0.0.1
- Initial release

</details>
