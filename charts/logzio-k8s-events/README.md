# Logz.io Kubernetes Events

Helm is a tool for managing packages of pre-configured Kubernetes resources using Charts.
Logzio-K8S-Events helm chart allows you to deploy a daemonset that will ship deployment event logs from your Kubernetes cluster to Logz.io.


**Note**: This chart is specifically for shipping Kubernetes deployment event logs only. For a chart that handles all telemetry data—including logs, metrics, traces, and SPM—please use our [Logzio Monitoring chart](https://github.com/logzio/logzio-helm/tree/master/charts/logzio-monitoring).


### Prerequisites:
* [Helm CLI](https://helm.sh/docs/intro/install/) installed
* Allow outgoing traffic to destination port 8071


### Configuration deployment:

#### 1. Add logzio-helm repo to your helm repo list

```shell
helm repo add logzio-helm https://logzio.github.io/logzio-helm
helm repo update
```

#### 2. Deploy

Replace `<<SHIPPING-TOKEN>>` with the [token](https://app.logz.io/#/dashboard/settings/general) of the account you want to ship to.

Replace `<<LISTENER-HOST>>` with your region’s host address (for example, `listener-eu.logz.io`). For more information on finding your account’s region, see [Account region](https://docs.logz.io/user-guide/accounts/account-region.html).

Replace `<<ENV-ID>>` with your Kubernetes cluster name.

```shell
helm install --namespace=monitoring \
--set global.logzioLogsToken='<<SHIPPING-TOKEN>>' \
--set global.logzioRegion='<<LOGZIO-REGION>>' \
--set global.env_id='<<ENV-ID>>' \
logzio-k8s-events logzio-helm/logzio-k8s-events
```

#### 3. Check Logz.io for your logs
Give your logs some time to get from your system to ours, and then open [Logz.io](https://app.logz.io/).


#### Optional Custom Listener
If you have an HTTP/s endpoint that receives JSON input than you can override the Logz.io listener by setting the `customListener` secret. 

Replace `<<CUSTOM-HOST>>` with your endpoint URL. 

```shell
helm install --namespace=monitoring \
--set global.logzioLogsToken='<<SHIPPING-TOKEN>>' \
--set global.customLogsEndpoint='<<CUSTOM-HOST>>' \
--set global.env_id='<<ENV-ID>>' \
logzio-k8s-events logzio-helm/logzio-k8s-events
```

#### Optional Settings

| Value | Description | Default |
|---|---|---|
| `debug` | Print each full event to the container's stdout. By default only a one-line summary is printed. | `false` |
| `sensitiveEnvNames` | Regex of additional env var names whose values are hashed, e.g. `internal_id\|^ssn$`. It extends the built-in pattern (`password`, `secret`, `token`, `api_key`, ...). | |
| `maskingHashKeySecret.name` | Name of a Secret holding the key for hashing sensitive values. Set it to keep hashes comparable across restarts. | Random key on each container start |
| `maskingHashKeySecret.key` | The entry in that Secret holding the hash key. Only used if `maskingHashKeySecret.name` is set. | `masking-hash-key` |
| `healthPort` | Port of the `/healthz` endpoint, which returns `200` once every informer cache synced and `503` before. | `8080` |
| `startupProbe` | Restarts the container if its caches have not synced within `periodSeconds` * `failureThreshold`. Keep it above the initial sync time of your cluster, as each restart lists every watched resource again. Set to `null` to disable. | `/healthz` every `10s`, `18` failures |
| `livenessProbe` | Restarts the container if `/healthz` stops responding after the caches synced. Set to `null` to disable. | `/healthz` every `30s`, `3` failures |

For example, to keep hashes comparable across restarts:

```shell
kubectl create secret generic k8s-events-hash-key -n monitoring --from-literal=masking-hash-key='<<RANDOM-KEY>>'

helm install --namespace=monitoring \
--set global.logzioLogsToken='<<SHIPPING-TOKEN>>' \
--set global.logzioRegion='<<LOGZIO-REGION>>' \
--set global.env_id='<<ENV-ID>>' \
--set maskingHashKeySecret.name=k8s-events-hash-key \
logzio-k8s-events logzio-helm/logzio-k8s-events
```

#### Deployment Events Versioning

To add a versioning indicator to our K8S 360 and Service Overview UI, you must include the specified annotation in the metadata of each resource whose versioning you wish to track. The 'View commit' button will link to the commit URL in your version control system (VCS) from the `logzio/commit_url` annotation value.

```yaml
metadata:
  annotations:
    logzio/commit_url: ""  
```

##### GitHub VCS Example 

Commit URL structure: `https://github.com/<account>/<repository>/commit/<commit-hash>`
   - Example: `https://github.com/logzio/logzio-k8s-events/commit/069c75c95caeca58dd0776405bb8dfb4eed3acb2`

### Uninstalling the Chart

The command removes all the k8s components associated with the chart and deletes the release.
To uninstall the `logzio-k8s-events` deployment:

```shell
helm uninstall --namespace=monitoring logzio-k8s-events
```

## Sending logs from nodes with taints

If you want to ship logs from any of the nodes that have a taint, make sure that the taint key values are listed in your in your daemonset configuration as follows:

```yaml
tolerations:
- key: 
  operator: 
  value: 
  effect: 
```

To determine if a node uses taints as well as to display the taint keys, run:

```sh
kubectl get nodes -o json | jq ".items[]|{name:.metadata.name, taints:.spec.taints}"
```
