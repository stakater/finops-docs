# On OpenShift

The FinOps Operator ships an operator bundle and a catalog index, so on OpenShift you install it through the Operator Lifecycle Manager rather than with Helm. Those artifacts are published to the project's own registry, so the install starts by adding a `CatalogSource` that points at the catalog image. Once that catalog is reachable, the rest is the standard OLM sequence: an `OperatorGroup`, a `Subscription`, then an `InstallPlan` that OLM resolves into a `ClusterServiceVersion`.

!!! note
    This procedure installs from the project's own catalog and does not depend on the operator appearing in the catalogs OpenShift ships with. Once you have added the catalog below, the package shows up on the console's **OperatorHub** page under that catalog's display name, and you can install it from there instead of applying the manifests by hand.

## What the project ships for OLM

| Artifact | Value |
| --- | --- |
| Package name | `finops-operator` |
| Bundle format | `registry+v1`, manifests in `manifests/`, metadata in `metadata/` |
| Channel declared by the bundle | `alpha` |
| `ClusterServiceVersion` name | `finops-operator.v<version>`, for example `finops-operator.v0.1.16` |
| Supported install mode | `AllNamespaces` only |
| Catalog image | `ghcr.io/stakater/finops-operator-catalog:v<version>` |
| Install namespace | `finops-operator-system` |

The bundle carries the same five CRDs, RBAC, and controller Deployment the Helm chart does, plus a set of `alm-examples` the console uses to fill in sample resources. It declares the two validating webhooks as `webhookdefinitions` on the `ClusterServiceVersion` rather than shipping a `ValidatingWebhookConfiguration` and a cert-manager `Certificate`, both `ValidatingAdmissionWebhook` entries targeting container port 443 and target port 9443 on the `finops-operator-controller-manager` Deployment. Webhook serving certificates are therefore the responsibility of OLM on this path, and cert-manager is not a prerequisite.

The `Subscription` manifest checked into the project uses channel `alpha`, matching the bundle's own annotation. The file-based catalog under the project's `catalog/` directory declares a single channel named `preview` and makes it the default, so the channel you need depends on which catalog image you point at. Read it off the cluster rather than assuming. The `PackageManifest` only exists once the `CatalogSource` below is added and reporting `READY`, so this is a check to come back to after that step:

```sh
oc get packagemanifest finops-operator -o jsonpath='{.status.channels[*].name}{"\n"}'
```

## Before you start

- `cluster-admin` on the cluster, and `oc` configured against it.
- A pull secret for the catalog and bundle images. Neither image can be pulled anonymously, so OLM needs credentials in the namespace holding the `CatalogSource`.
- PostgreSQL, Prometheus and OpenCost, and the two Secrets that point the operator at them. See below.

!!! note
    Installing from the Red Hat certified catalog? The package is already in OperatorHub, so skip the pull secret and the catalog source. Provide the dependencies, then install it from the console into `finops-operator-system`.

## Provide the dependencies

The bundle installs only the operator and the gateway. OLM can't install PostgreSQL, Prometheus or OpenCost for you: a bundle may only carry a fixed set of kinds, and shipping Secrets in a public bundle would publish their credentials. Deploy them first, under the names the bundle expects:

| What | Required name | Notes |
| --- | --- | --- |
| Install namespace | `finops-operator-system` | The names below are fixed to it |
| OpenCost Deployment | `finops-operator-opencost` in `finops-operator-system` | The operator restarts it when prices change |
| OpenCost custom pricing ConfigMap | `finops-operator-custom-pricing-configs` | OpenCost reads it; the operator writes the active `PriceBook` into it |
| PostgreSQL Secret | `finops-operator-postgres-config`, key `POSTGRES_CONNECTION_STRING` | Read by both the controller and the gateway |
| OpenCost Secret | `finops-operator-opencost-config`, key `OPENCOST_CONNECTION_STRING` | The OpenCost API URL, port 9003 by default |

Prometheus has no fixed name: only OpenCost talks to it. The OLM path offers no equivalent of chart values, so the other names are not configurable. There are two ways to get there.

### Option 1: MTO Dependencies Operator

The MTO Dependencies Operator ships `Postgres`, `Prometheus` and `OpenCost` resources already wired for the FinOps Operator. Its chart and image are in a private registry, so you need the `ghcr.io` credentials Stakater provides. Install it, then apply the resources below. Replace the two passwords first.

```sh
oc create namespace finops-operator-system

helm registry login ghcr.io --username '<username>' --password '<token>'

oc create secret docker-registry stakater-ghcr \
  --docker-server=ghcr.io \
  --docker-username='<username>' \
  --docker-password='<token>' \
  --namespace finops-operator-system

helm install mto-dependencies-operator oci://ghcr.io/stakater/charts/mto-dependencies-operator \
  --version 0.0.5 --namespace finops-operator-system \
  --set 'imagePullSecrets[0].name=stakater-ghcr'

oc wait --for=condition=available deployment/mto-dependencies-operator-controller-manager \
  -n finops-operator-system --timeout=5m

oc apply -f - <<'EOF'
apiVersion: dependencies.tenantoperator.stakater.com/v1alpha1
kind: Postgres
metadata:
  name: finops-operator-postgres
  namespace: finops-operator-system
spec:
  global:
    postgresql:
      auth:
        username: "finopsuser"
        database: "finopsdb"
        password: "<db-password>"
        postgresPassword: "<superuser-password>"
    imagePullSecrets: []
  image:
    repository: ghcr.io/stakater/public/mto/postgresql
    tag: "18.2"
    pullPolicy: IfNotPresent
    pullSecrets: []
  primary:
    persistence:
      enabled: false
    extraVolumeMounts:
      - name: empty-dir
        mountPath: /var/run/postgresql
    extraEnvVars:
      - name: POSTGRES_DB
        value: "finopsdb"
    resources: {}
  shmVolume:
    enabled: true
---
apiVersion: dependencies.tenantoperator.stakater.com/v1alpha1
kind: Prometheus
metadata:
  name: finops-operator-prometheus
  namespace: finops-operator-system
spec:
  rbac:
    create: true
  configmapReload:
    prometheus:
      enabled: true
      name: configmap-reload
      image:
        repository: quay.io/prometheus-operator/prometheus-config-reloader
        tag: v0.86.1
        pullPolicy: IfNotPresent
      containerSecurityContext: {}
  server:
    name: server
    image:
      repository: quay.io/prometheus/prometheus
      tag: v3.5.0
    replicaCount: 1
    persistentVolume:
      enabled: false
      size: "2Gi"
    securityContext: null
    containerSecurityContext: null
    global:
      scrape_interval: 1m
      scrape_timeout: 10s
      evaluation_interval: 1m
    daemonSet:
      enabled: false
    resources: {}
    retention: "15d"
    service:
      enabled: true
      type: ClusterIP
      securityContext: {}
    podSecurityContext: {}
  alertmanager:
    enabled: false
  kube-state-metrics:
    enabled: true
    securityContext:
      enabled: false
    containerSecurityContext: {}
  prometheus-node-exporter:
    enabled: true
    rbac:
      pspEnabled: false
    securityContext: {}
    containerSecurityContext: {}
    hostNetwork: false
    hostPID: false
    extraHostVolumeMounts: []
  prometheus-pushgateway:
    enabled: false
  commonMetaLabels: {}
  persistentVolume:
    enabled: true
  extraScrapeConfigs: |
    - job_name: finops-operator-prometheus-opencost
      honor_labels: true
      scrape_interval: 1m
      scrape_timeout: 10s
      metrics_path: /metrics
      scheme: http
      dns_sd_configs:
        - names:
            - finops-operator-opencost.finops-operator-system.svc.cluster.local
          type: A
          port: 9003
---
apiVersion: dependencies.tenantoperator.stakater.com/v1alpha1
kind: OpenCost
metadata:
  name: finops-operator-opencost
  namespace: finops-operator-system
spec:
  imagePullPolicy: IfNotPresent
  opencost:
    cloudIntegrationSecret: ""
    cloudCost:
      enabled: false
      refreshRateHours: 6
      runWindowDays: 3
      monthToDateInterval: 6
      queryWindowDays: 7
    customPricing:
      enabled: true
      configmapName: finops-operator-custom-pricing-configs
      createConfigmap: false
      provider: default
    exporter:
      resources: {}
      persistence:
        enabled: false
      cloudProviderApiKey: ""
      defaultClusterId: "default-cluster"
      extraEnv:
        PRICING_CONFIGMAP_NAME: finops-operator-custom-pricing-configs
    ui:
      enabled: false
      resources: {}
    prometheus:
      internal:
        enabled: false
      external:
        enabled: true
        url: "http://finops-operator-prometheus-server.finops-operator-system.svc.cluster.local"
    metrics:
      kubeStateMetrics:
        emitPodAnnotations: true
        emitNamespaceAnnotations: true
        emitKsmV1Metrics: true
        emitKsmV1MetricsOnly: false
      config:
        enabled: false
        # configmapName: custom-metrics
        # disabledMetrics: []
  service:
    type: ClusterIP
    port: 9003
  serviceMonitor:
    enabled: false
  ingress:
    enabled: false
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: finops-operator-custom-pricing-configs
  namespace: finops-operator-system
  labels:
    app.kubernetes.io/managed-by: finops-operator
data:
  default.json: |
    {
      "CPU": "0.031611",
      "GPU": "0.95",
      "RAM": "0.004237",
      "description": "Default pricing - update via PriceBook CR",
      "internetNetworkEgress": "0.01",
      "regionNetworkEgress": "0.01",
      "spotCPU": "0.012644",
      "spotRAM": "0.001695",
      "storage": "0.00005479452",
      "zoneNetworkEgress": "0.01",
      "provider": "custom"
    }
EOF
```

!!! warning
    This PostgreSQL has persistence disabled, so its data is lost when the pod restarts. Set `primary.persistence.enabled: true` on the `Postgres` resource for anything you want to keep.

Then create the Secrets, pointing at the services those resources create:

```sh
oc create secret generic finops-operator-postgres-config \
  --namespace finops-operator-system \
  --from-literal=POSTGRES_CONNECTION_STRING='postgresql://finopsuser:<db-password>@finops-operator-postgres-postgresql.finops-operator-system.svc.cluster.local:5432/finopsdb?sslmode=disable'

oc create secret generic finops-operator-opencost-config \
  --namespace finops-operator-system \
  --from-literal=OPENCOST_CONNECTION_STRING='http://finops-operator-opencost.finops-operator-system.svc.cluster.local:9003'
```

### Option 2: Bring your own stack

Any PostgreSQL the cluster can reach works; the operator applies its schema migrations on first start. Run OpenCost as the Deployment `finops-operator-opencost` in `finops-operator-system`, with custom pricing enabled and reading the ConfigMap `finops-operator-custom-pricing-configs` (in the OpenCost Helm chart: `opencost.customPricing.enabled=true`, `configmapName` set to that name), and pointed at a Prometheus that scrapes the cluster's kube-state-metrics and cAdvisor metrics. Then create the Secrets:

```sh
oc create namespace finops-operator-system

oc create secret generic finops-operator-postgres-config \
  --namespace finops-operator-system \
  --from-literal=POSTGRES_CONNECTION_STRING='postgres://finops:PASSWORD@postgres.example.svc:5432/finops?sslmode=require'

oc create secret generic finops-operator-opencost-config \
  --namespace finops-operator-system \
  --from-literal=OPENCOST_CONNECTION_STRING='http://finops-operator-opencost.finops-operator-system.svc:9003'
```

See [installation overview](overview.md) for what each dependency is for.

## Add the catalog source

Put the `CatalogSource` where your `Subscription` will point at it. On OpenShift that is conventionally `openshift-marketplace`; the manifest in the project targets `olm`, because it was written for a local kind cluster. Whichever you choose, the `Subscription`'s `sourceNamespace` has to match.

```sh
oc create secret docker-registry finops-operator-pull \
  --docker-server=ghcr.io \
  --docker-username='<username>' \
  --docker-password='<token>' \
  --namespace openshift-marketplace

oc apply -f - <<'EOF'
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: finops-operator-catalog
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: ghcr.io/stakater/finops-operator-catalog:v0.1.16
  displayName: FinOps Operator Catalog
  publisher: stakater
  secrets:
    - finops-operator-pull
EOF
```

A healthy catalog reports `READY` and runs a pod serving its gRPC endpoint:

```sh
oc get catalogsource finops-operator-catalog -n openshift-marketplace \
  -o jsonpath='{.status.connectionState.lastObservedState}{"\n"}'
oc get packagemanifest finops-operator
```

If the catalog pod stays in `ImagePullBackOff`, the pull secret is missing or lacks access to the image. Nothing downstream resolves until the `PackageManifest` appears.

## Create an OperatorGroup

The `ClusterServiceVersion` supports only the `AllNamespaces` install mode, so the `OperatorGroup` must watch all namespaces. An empty `targetNamespaces` list is how that is expressed.

```sh
oc apply -f - <<'EOF'
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: finops-operator-operatorgroup
  namespace: finops-operator-system
spec:
  targetNamespaces: []
EOF
```

An `OperatorGroup` scoped to a single namespace leaves the `Subscription` unresolvable, because no install mode the bundle supports matches it.

## Subscribe to the operator

```sh
oc apply -f - <<'EOF'
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: finops-operator-subscription
  namespace: finops-operator-system
spec:
  channel: alpha
  name: finops-operator
  source: finops-operator-catalog
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
EOF
```

`installPlanApproval: Automatic` is what the project's own manifest uses and lets OLM apply new versions from the channel as they arrive. Use `Manual` where you want to review each upgrade, and add `startingCSV: finops-operator.v<version>` to pin the version the first `InstallPlan` resolves to.

## Check the InstallPlan and the CSV

OLM creates an `InstallPlan` in the operator namespace and then a `ClusterServiceVersion`. Both carry the state you need:

```sh
oc get installplan -n finops-operator-system
oc get csv -n finops-operator-system
```

An `InstallPlan` in `Complete` and a `ClusterServiceVersion` phase of `Succeeded` mean OLM applied the bundle. With `installPlanApproval: Manual`, the plan sits at `RequiresApproval` until you patch `spec.approved` to `true`.

A `Succeeded` phase says the manifests were applied, not that the controller is serving. Check the workload it created:

```sh
oc get deployment -n finops-operator-system
oc logs -n finops-operator-system deployment/finops-operator-controller-manager
```

The bundle creates two Deployments: `finops-operator-controller-manager`, and `finops-operator-finops-gateway-gateway`, which runs the FinOps Gateway image and connects to the same PostgreSQL database and listens on port 8080. A controller pod stuck in `CreateContainerConfigError` almost always means one of the two Secrets, or one of their keys, is missing. Reconciliation only begins once the manager reports it is running; the resources it then acts on are the ones you create.

The bundle installs no `PriceBook` and no `CostJob`, so nothing is priced or collected until you author them. The [quick start](../quick-start.md) walks through that, and [PriceBook](../../concepts/pricebook.md) and [CostJob](../../concepts/costjob.md) explain the resources.

## Installing with Helm on OpenShift instead

Nothing forces the OLM path on OpenShift. The Helm chart runs there too, and it is the only way to reach the configuration surface, which includes the Secret names, the OpenCost Deployment to restart, the optional starter `PriceBook` and `CostJob`, and Multi Tenant Operator mode. On OpenShift, set `openshift.enabled=true` and `certManager.enabled=false` so the platform issues the webhook serving certificate instead of cert-manager. See [on Kubernetes](kubernetes.md).

## Next

- [Quick start](../quick-start.md) to get from a running operator to a Subscription accruing charges.
- [Architecture](../../concepts/architecture.md) for what the installed Deployment and the generated CronJobs do.
- [Uninstalling](../uninstalling.md#the-olm-path) to remove the operator and its OLM objects.
