# service

![Version: 0.6.9](https://img.shields.io/badge/Version-0.6.9-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

A Helm chart for Kubernetes.

When gateway.enabled is true, the chart creates **Gateway API** resources separately from Ingress:

- **HTTPRoute** (gateway.networking.k8s.io/v1) – routes traffic from a Gateway to this service (hostnames and paths from gateway.hosts).
- **HealthCheckPolicy** (networking.gke.io/v1) – GKE health check policy for the service when gateway.healthCheck.enabled is true (TCP or HTTP).
- **GCPBackendPolicy** (networking.gke.io/v1) – configures the Gateway backend Service when gateway.backendPolicy.enabled is true: binds a Cloud Armor security policy, optional IAP, optional connection draining (gateway.backendPolicy.connectionDraining.drainingTimeoutSec) so in-flight requests finish before a backend is removed, and optional per-pod capacity (gateway.backendPolicy.maxRatePerEndpoint) for GKE traffic-based autoscaling.

Ingress resources are unchanged; you can use Ingress only, Gateway only, or both.

When cronRunner.enabled is true, the chart runs one **supercronic** Deployment (plus a ConfigMap holding the crontab and the run-cron and run-job scripts)
that calls an in-cluster service over HTTP on the schedules listed in cronRunner.crons, sending an optional token header read from Vault.
It is off by default and does not change the rendered output of existing releases.
To run one cron now: `kubectl exec deploy/<release>-cron-runner -c cron-runner -- /etc/cron-runner/run-job NAME`
(`--list` shows names; `--force` also runs a disabled cron). A per-cron lock stops a manual run overlapping a scheduled one.
Each run writes one JSON log line (cron, schedule, trigger, method, url, http_code, http_class, result, duration_ms, curl_exit, level).
cronRunner.nodeSelectorLabels, cronRunner.nodeTolerations and cronRunner.priorityClassName place the runner pod apart from the service's pods (for example on on-demand nodes).

autoscaling.extraMetrics appends extra autoscaling/v2 metric entries (for example the Object metric
autoscaling.googleapis.com|gclb-capacity-fullness on the Service) to the HPA after the CPU and memory targets,
so the HPA can scale on load balancer traffic, alone or together with CPU and memory.

When networkPolicy.enabled and networkPolicy.internetOnly.enabled are true, the chart creates an egress-only
NetworkPolicy that allows DNS and public internet traffic while excluding common private/internal CIDRs.
NetworkPolicy works by IP/CIDR, so add the actual cluster Pod, Service, and internal VPC CIDRs to
networkPolicy.internetOnly.ipBlock.except when they are outside the defaults.

**Homepage:** <https://github.com/Breadfast/helm-chart>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| DevOps-team | <devops@breadfast.com> |  |

## Source Code

* <https://github.com/Breadfast/helm-chart>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| argoPreSyncValidator | object | `{"annotations":{},"backoffLimit":1,"command":["php","-l","/vault/secrets/wp-config.php"],"enabled":false,"ttlSecondsAfterFinished":60}` | If true, create ArgoCD PreSync job to validate environment variables injected from Vault |
| argorollouts.dynamicStableScale | bool | `true` |  |
| argorollouts.enabled | bool | `false` |  |
| argorollouts.gatewayAPI.httpRouteNamespace | string | `""` | Namespace of the HTTPRoute(s) the plugin manages. Empty = the release namespace. |
| argorollouts.gatewayAPI.httpRoutes | list | `[]` | Explicit list of HTTPRoute names for the plugin to manage. Leave empty (recommended) to    auto-derive the names from the HTTPRoutes this chart renders (matches the chunking in    httproute.yaml). Set only to override. |
| argorollouts.steps[0].setWeight | int | `20` |  |
| argorollouts.steps[1].pause.duration | string | `"1m"` |  |
| argorollouts.steps[2].setWeight | int | `60` |  |
| argorollouts.steps[3].pause | object | `{}` |  |
| argorollouts.trafficRouting | string | `"nginx"` | Canary traffic router. "nginx" (default, legacy) keeps the historical    trafficRouting.nginx.stableIngress behavior. "gatewayAPI" switches the Rollout to the    argoproj-labs/gatewayAPI plugin, which weights the stable vs canary backendRefs on this    service's Gateway API HTTPRoute(s) so setWeight shifts REAL traffic. "gatewayAPI" requires    gateway.enabled=true (or ingress.type=gateway) AND the plugin installed in the controller. |
| autoscaling.enabled | bool | `false` |  |
| autoscaling.extraMetrics | list | `[]` | Extra autoscaling/v2 metric entries, appended verbatim to the HPA's    spec.metrics after the CPU and memory entries (targetCPUUtilizationPercentage /    targetMemoryUtilizationPercentage). Lets the HPA scale on Object, Pods or External    metrics. With both percentage targets unset, these are the only metrics.    GKE traffic-based autoscaling (scale on load balancer requests per pod) pairs this    with gateway.backendPolicy.maxRatePerEndpoint; one HPA per Deployment and Service.    With stableBurst.enabled the HPA scales only the burst Deployment, while the    Service-level traffic metric counts all pods, so size the target with that in mind.    https://cloud.google.com/kubernetes-engine/docs/how-to/horizontal-pod-autoscaling |
| containerEnv | map | `[]` | Environment variable map |
| cronJob.create | bool | `false` | If true, creates CronJob resources from `cronJob.crons` |
| cronJob.crons | list | `[]` | CronJob definitions. Each entry supports `name`, `schedule`, optional `suspend`, optional `concurrencyPolicy`, optional `useDeploymentImage`, `restartPolicy`, `serviceAccount`, `annotations`, and `containers`. When `useDeploymentImage` is true, every container uses the main Deployment's image repository and tag. |
| cronRunner | object | `{"crons":[],"enabled":false,"host":"","image":{"pullPolicy":"IfNotPresent","repository":"","tag":""},"nodeSelectorLabels":{},"nodeTolerations":[],"priorityClassName":"","resources":{"limits":{"memory":"128Mi"},"requests":{"cpu":"20m","memory":"64Mi"}},"runAsUser":10001,"serviceAccount":"","target":"","timeout":180,"vault":{"path":"","role":""}}` | In-cluster HTTP cron runner: one supercronic Deployment that calls `target` + each cron's `path` on its `schedule` (UTC), sending `Host: host`, and `token: <vault key value>` when a cron sets `token`. Entries: `name` (DNS label, unique), `schedule` (5 fields), `path` (starts with /), optional `method` (GET|POST|PUT|DELETE, default GET), `token` (Vault key), `timeout` (seconds), `enabled` (default true; false keeps the line commented out). Usually set from a cron.yaml value file. |
| cronRunner.host | string | `""` | Host header sent with every call |
| cronRunner.image.tag | string | `""` | Tag, or tag@sha256:digest |
| cronRunner.nodeSelectorLabels | object | `{}` | Runner pod's nodeSelector. Empty uses the service's nodeSelectorLabels.    The runner is a single replica, so pin it to on-demand nodes where the service runs on spot. |
| cronRunner.nodeTolerations | list | `[]` | Runner pod's tolerations. Empty uses the service's nodeTolerations. |
| cronRunner.priorityClassName | string | `""` | Runner pod's PriorityClass, so it can still be scheduled on a full node pool. Empty sets none. |
| cronRunner.target | string | `""` | Base URL the crons call, e.g. http://breadfast-cron-service.production.svc.cluster.local |
| cronRunner.timeout | int | `180` | Default per-call timeout in seconds |
| cronRunner.vault.path | string | `""` | Vault secret whose keys the crons' `token` fields name |
| datadog | bool | `{"enabled":false}` | If true, Add datadog labels to pods and deployments |
| deploymentLabels | object | `{}` |  |
| destinationRule.enabled | bool | `false` |  |
| destinationRule.trafficPolicy | object | `{}` |  |
| entrypointOverride | bool | `{"enabled":false}` | If true, Override to the Entrypoint |
| extraService.enabled | bool | `false` |  |
| extraService.port | int | `9113` |  |
| extraService.portName | string | `"extraport"` |  |
| extraService.targetPort | int | `9113` |  |
| extraService.type | string | `"ClusterIP"` |  |
| fullnameOverride | string | `""` |  |
| gateway | bool | `{"annotations":{},"backendPolicy":{"connectionDraining":{},"enabled":false,"maxRatePerEndpoint":null,"securityPolicy":""},"enabled":false,"gatewayName":"","gatewayNamespace":"gateway-infra","healthCheck":{"checkIntervalSec":30,"enabled":false,"healthyThreshold":1,"port":80,"timeoutSec":10,"type":"TCP","unhealthyThreshold":5},"hosts":[],"sectionName":""}` | If true, creates Gateway API resources (HTTPRoute + optional HealthCheckPolicy) separately from Ingress. Ingress can remain enabled for traditional Ingress; gateway resources are independent. |
| gateway.annotations | object | `{}` | Additional annotations for HTTPRoute |
| gateway.backendPolicy | object | `{"connectionDraining":{},"enabled":false,"maxRatePerEndpoint":null,"securityPolicy":""}` | GKE GCPBackendPolicy (networking.gke.io/v1). When enabled, binds a Cloud Armor    security policy to the backend Service used by the Gateway (e.g. for edge IP    blocking / rate limiting). The referenced securityPolicy must already exist in    the same GCP project before this resource is applied. |
| gateway.backendPolicy.connectionDraining | object | `{}` | Connection draining for the Gateway backend Service. When drainingTimeoutSec    is set, the load balancer keeps existing connections open for up to this many    seconds after a backend is removed (rolling update, scale-down, termination),    letting in-flight requests finish before the connection is dropped. Leave empty    to disable (default); nothing is rendered unless drainingTimeoutSec is set.    Valid range 0-3600 seconds.    https://cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources#configure_draining_timeout |
| gateway.backendPolicy.maxRatePerEndpoint | int | `nil` | Requests per second one pod (endpoint) is sized to serve, rendered as    spec.default.maxRatePerEndpoint. The load balancer uses it as the backend's    capacity, and it is what the GKE traffic-based autoscaling metric    autoscaling.googleapis.com|gclb-capacity-fullness is measured against    (see autoscaling.extraMetrics). Single-cluster Gateway classes only; the    Service must not be type LoadBalancer. Leave null to render nothing.    https://cloud.google.com/kubernetes-engine/docs/how-to/horizontal-pod-autoscaling |
| gateway.backendPolicy.securityPolicy | string | `""` | Name of a Cloud Armor security policy. Required when backendPolicy.enabled    is true UNLESS iap.enabled is true, connectionDraining.drainingTimeoutSec    is set, OR maxRatePerEndpoint is set (IAP-only, draining-only or    capacity-only policies need no securityPolicy). |
| gateway.gatewayName | string | `""` | Gateway name for HTTPRoute parentRefs (e.g. breadfast-gateway) |
| gateway.gatewayNamespace | string | `"gateway-infra"` | Gateway namespace for parentRefs (e.g. gateway-infra) |
| gateway.healthCheck | object | `{"checkIntervalSec":30,"enabled":false,"healthyThreshold":1,"port":80,"timeoutSec":10,"type":"TCP","unhealthyThreshold":5}` | GKE HealthCheckPolicy (networking.gke.io/v1). When enabled, creates a HealthCheckPolicy targeting the service. |
| gateway.healthCheck.checkIntervalSec | int | `30` | Check interval in seconds |
| gateway.healthCheck.healthyThreshold | int | `1` | Healthy threshold count |
| gateway.healthCheck.port | int | `80` | Port for health check (e.g. app port 3000; can differ from service port) |
| gateway.healthCheck.timeoutSec | int | `10` | Timeout in seconds |
| gateway.healthCheck.type | string | `"TCP"` | Health check type: TCP or HTTP |
| gateway.healthCheck.unhealthyThreshold | int | `5` | Unhealthy threshold count |
| gateway.hosts | list | `[]` | Hosts and paths for HTTPRoute. Each path may include Gateway API queryParams    matchers with type Exact or RegularExpression, and an optional HTTP method    matcher (GET, HEAD, POST, PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH).    Requests with another method do not match the rule and fall through to the next one.    Example:    hosts:      - host: www.example.com        paths:          - path: /navigator            pathType: Prefix            method: GET            queryParams:              - name: warehouseId                type: Exact                value: warehouse-id |
| gateway.sectionName | string | `""` | Gateway listener name to attach the HTTPRoute to (e.g. https). Empty attaches to every    listener on the Gateway. Use `https` on a host that has a gateway-wide HTTP->HTTPS    redirect, otherwise the host-specific route also answers on the HTTP listener and the    redirect never applies. |
| gcpVolumeMounts | bool | `{"enabled":false}` | If true, add annotation o enable GCP Volume Mounts (GCSFuse) |
| goreplay.args[0] | string | `"-input-raw"` |  |
| goreplay.args[1] | string | `"any:80"` |  |
| goreplay.args[2] | string | `"--output-file"` |  |
| goreplay.args[3] | string | `"/traffic/requests-%Y-%m-%d-%H.log"` |  |
| goreplay.args[4] | string | `"-verbose"` |  |
| goreplay.args[5] | string | `"2"` |  |
| goreplay.args[6] | string | `"--output-file-append"` |  |
| goreplay.enabled | bool | `false` |  |
| goreplay.gcpbucketName | string | `"goreplay-non-prod"` |  |
| goreplay.image | string | `"us-central1-docker.pkg.dev/prj-n-floating-623c/apps/goreplay:latest"` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"repo/image"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| ingress | bool | `{"enabled":false}` | If true, Creats Ingress DNS name to expose the service publicly |
| istio | object | `{"enabled":false,"hosts":[],"retries":{},"timeout":"","trafficPolicy":{}}` | Istio traffic management (VirtualService + DestinationRule), INDEPENDENT of Argo Rollouts.    When istio.enabled, the chart renders a VirtualService + DestinationRule for this service,    including resilience (timeouts, retries, circuit breaking) — usable even with argorollouts disabled.    When argorollouts.enabled is ALSO true, the chart makes them canary-aware (stable/canary subsets +    a weighted "primary" route that Argo Rollouts drives) and wires trafficRouting.istio into the    Rollout; otherwise it renders a plain route (100% -> the service) with the same resilience.    Requires the workload to run in an Istio-injected namespace. |
| istio.hosts | list | `[]` | Hosts for the VirtualService. Empty defaults to ["<fullname>-service"] (in-cluster east-west). |
| istio.retries | object | `{}` | Istio HTTPRetry, e.g. {attempts: 2, perTryTimeout: "800ms", retryOn: "5xx,reset,connect-failure"} |
| istio.timeout | string | `""` | HTTP route timeout (e.g. "2s"). Empty = no timeout. |
| istio.trafficPolicy | object | `{}` | DestinationRule trafficPolicy for resilience / circuit breaking (connectionPool,    outlierDetection, tls, ...). Argo Rollouts only edits the subsets, leaving this intact. |
| keda.advanced | object | `{}` | Extra ScaledObject `advanced` config, merged over the scaling behavior the chart generates. |
| keda.enabled | bool | `false` | If true, create a KEDA ScaledObject and suppress the chart-generated HPA. |
| keda.triggers | list | `[]` | KEDA triggers, passed through to the ScaledObject as written. Required when keda.enabled is true. |
| livenessProbe | object | `{}` |  |
| multiIngress | bool | `{"enabled":false}` | If true, Creats Multible Ingresses DNS name to expose the service publicly |
| nameOverride | string | `""` |  |
| networkPolicy | object | `{"annotations":{},"egress":[],"enabled":false,"ingress":[],"internetOnly":{"allowDNS":true,"dns":{"namespaceSelector":{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}},"podSelector":{"matchLabels":{"k8s-app":"kube-dns"}},"ports":[{"port":53,"protocol":"UDP"},{"port":53,"protocol":"TCP"}]},"enabled":false,"ipBlock":{"cidr":"0.0.0.0/0","except":["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","100.64.0.0/10","127.0.0.0/8","169.254.0.0/16","224.0.0.0/4","240.0.0.0/4"]}},"podSelector":{},"policyTypes":["Egress"]}` | NetworkPolicy configuration for controlling pod network traffic |
| networkPolicy.annotations | object | `{}` | Additional annotations for the NetworkPolicy |
| networkPolicy.egress | list | `[]` | Raw additional egress rules appended after the internetOnly rules |
| networkPolicy.enabled | bool | `false` | If true, creates a NetworkPolicy for the main service workload pods |
| networkPolicy.ingress | list | `[]` | Raw ingress rules. Only used when policyTypes includes Ingress or when rules are provided |
| networkPolicy.internetOnly | object | `{"allowDNS":true,"dns":{"namespaceSelector":{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}},"podSelector":{"matchLabels":{"k8s-app":"kube-dns"}},"ports":[{"port":53,"protocol":"UDP"},{"port":53,"protocol":"TCP"}]},"enabled":false,"ipBlock":{"cidr":"0.0.0.0/0","except":["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","100.64.0.0/10","127.0.0.0/8","169.254.0.0/16","224.0.0.0/4","240.0.0.0/4"]}}` | Internet-only egress profile. Allows DNS and public internet while excluding private/internal CIDRs |
| networkPolicy.internetOnly.allowDNS | bool | `true` | If true, allows DNS egress to the configured DNS pods |
| networkPolicy.internetOnly.dns | object | `{"namespaceSelector":{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}},"podSelector":{"matchLabels":{"k8s-app":"kube-dns"}},"ports":[{"port":53,"protocol":"UDP"},{"port":53,"protocol":"TCP"}]}` | DNS egress target used by the internetOnly profile |
| networkPolicy.internetOnly.dns.namespaceSelector | object | `{"matchLabels":{"kubernetes.io/metadata.name":"kube-system"}}` | Namespace selector for DNS pods |
| networkPolicy.internetOnly.dns.podSelector | object | `{"matchLabels":{"k8s-app":"kube-dns"}}` | Pod selector for DNS pods |
| networkPolicy.internetOnly.dns.ports | list | `[{"port":53,"protocol":"UDP"},{"port":53,"protocol":"TCP"}]` | DNS ports allowed by the internetOnly profile |
| networkPolicy.internetOnly.enabled | bool | `false` | If true, adds DNS and public internet egress rules |
| networkPolicy.internetOnly.ipBlock | object | `{"cidr":"0.0.0.0/0","except":["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","100.64.0.0/10","127.0.0.0/8","169.254.0.0/16","224.0.0.0/4","240.0.0.0/4"]}` | Public egress ipBlock used by the internetOnly profile |
| networkPolicy.internetOnly.ipBlock.cidr | string | `"0.0.0.0/0"` | Public internet CIDR allowed by the internetOnly profile |
| networkPolicy.internetOnly.ipBlock.except | list | `["10.0.0.0/8","172.16.0.0/12","192.168.0.0/16","100.64.0.0/10","127.0.0.0/8","169.254.0.0/16","224.0.0.0/4","240.0.0.0/4"]` | CIDRs excluded from public internet egress. Add cluster Pod, Service, and internal VPC CIDRs here if they are outside these defaults |
| networkPolicy.podSelector | object | `{}` | Custom NetworkPolicy podSelector. When empty, selects the main Deployment/Rollout pods using the chart selector labels |
| networkPolicy.policyTypes | list | `["Egress"]` | NetworkPolicy policy types. Defaults to Egress only so ingress traffic remains unchanged |
| nodeSelectorLabels | object | `{}` | Provide node groups selector |
| nodeTolerations | list | `[]` | Node Tolerations. Tolerations allow the scheduler to schedule pods with matching taints |
| pdb.enabled | bool | `false` |  |
| pdb.minAvailable | string | `"60%"` |  |
| podAffinity | object | `{}` | Pod affinity rule. Default affinity rule is set to make sure pods are not deployed on the same node |
| podAnnotations | object | `{}` |  |
| podAntiAffinity | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext | object | `{}` |  |
| priorityClassName | string | `""` | Name of an existing PriorityClass. Empty means cluster default (priority 0). |
| readinessProbe | object | `{}` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| rollingStrategy | string | `"RollingUpdate"` | Specify deployment rolling strategy: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy |
| securityContext | object | `{}` |  |
| service.annotations | object | `{}` | Additional annotations for the Kubernetes Service |
| service.name | string | `"http"` | Service port name when single port service |
| service.port | int | `80` | Kubernetes service port when single port service |
| service.ports | list | `[]` | Used when the service container requires multiple ports. The port parameter will be ignored if this is set.    Example:       - name: http         port: 8069         targetPort: 8069       - name: websocket         port: 8072         targetPort: 8072       - name: xmlrpc         port: 8071         targetPort: 8071 |
| service.targetPort | int | `80` |  |
| service.type | string | `"ClusterIP"` | Service type, can be either `ClusterIP`, `NodePort`, `LoadBalancer` or `ExternalName` |
| serviceAccount.annotations | object | `{}` | If not set and create is true, a name is generated using the fullname template |
| serviceAccount.create | bool | `false` | If true, creates service account |
| serviceAccount.name | string | `""` |  |
| stableBurst.burst.maxReplicas | int | `nil` | Maximum burst replicas. Defaults to the autoscaler maximum minus the stable replicas. |
| stableBurst.burst.minReplicas | int | `1` | Minimum burst replicas. The HPA needs >= 1; KEDA may use 0. |
| stableBurst.enabled | bool | `false` | If true, render a stable and a burst Deployment: baseline replicas on on-demand nodes, overflow on spot (see the stableBurst comment in values.yaml). |
| stableBurst.onDemand | string | `"preferred"` | "preferred" (stable pods fall back to spot when on-demand is full) or "required" (they stay Pending). |
| stableBurst.priorityClassName | string | `""` | PriorityClass for the stable pods, e.g. prod-baseline-critical or prod-baseline. Required when enabled; the class must already exist in the cluster. |
| stableBurst.stableReplicas | int | `nil` | Fixed replica count of the stable Deployment. Defaults to autoscaling.minReplicas, or keda.minReplicaCount. |
| startupProbe | object | `{}` |  |
| topologySpreadConstraints | list | `[]` | Spread replicas across nodes or zones. See the comment above for how this differs from podAntiAffinity. |
| vaultAgent | bool | `{"enabled":false}` | If true, It will inject Vault Agent to get secrets from Vault |
| virtualService.enabled | bool | `false` |  |
| virtualService.hosts | list | `[]` |  |
| virtualService.http | object | `{}` |  |
| volumeMounts | list | `[]` | List of volumes to attach |
| volumes | list | `[]` | To add GCP Bucket as volume, use the following format - name: volume-name   csi:     driver: gcsfuse.csi.storage.gke.io     volumeAttributes:       bucketName: gcp-bucket-name       mountOptions: "implicit-dirs"       gcsfuseLoggingSeverity: warning |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
