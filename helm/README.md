# Helm chart: datausa-pytesseract

Deploys the DataUSA LogicLayer / tesseract-olap API on the Datawheel on-prem K3s
platform: a single-node cluster with an external nginx/TLS proxy ("hercules")
and per-project namespaces that enforce Pod Security `restricted`, a quota and
default-deny networking.

This chart follows the platform contract in
`setup-k3s/docs/helm-chart.md` §5. It is not the old GKE chart: image digests,
external Secrets and NetworkPolicies are supported; cert-manager, TLS and the
`nginx.org/*` annotations are not. The legacy `helm/<project>.yaml` values files
and the `google-gke-*` workflows target the old chart and are left as reference
only; the active GCE workflows (`google-registry-gce-*.yml`) deploy via Compose
and do not use this chart.

## What it creates

- a `Deployment` with startup, readiness and liveness probes;
- a `ClusterIP` `Service` on port `7777`;
- an `Ingress` (class `nginx`, no TLS) when `ingress.enabled` is true;
- a `NetworkPolicy` that allows ingress-nginx to reach the pod and only the
  egress rules you list;
- a `ServiceAccount` with no mounted token;
- an optional `HorizontalPodAutoscaler` (disabled by default).

It does **not** create Secrets, Redis, TLS certificates, DNS records or the
hercules vhost. It also does not reproduce the old nginx cache or CORS headers;
see [Hercules vhost responsibilities](#hercules-vhost-responsibilities).

## Requirements

- A namespace made by `setup-k3s/scripts/new-app-namespace.sh` (Pod Security
  `restricted`, quota, LimitRange, default-deny plus DNS).
- A registry pull Secret named `regcred` in that namespace, normally copied
  with `setup-k3s/scripts/new-regcred.sh --from-namespace`.
- A ClickHouse database and its Secret from
  `setup-k3s/scripts/new-app-db.sh <ns> datausa-pytesseract ch` (or an
  equivalent external database). That Secret holds `TESSERACT_BACKEND`, which
  the app requires at startup.
- An image built from this repository. The Dockerfile creates the runtime user
  with numeric UID/GID `1000`, matching `runAsUser`/`runAsGroup` in the chart.

## Values

| Key | Default | Notes |
|---|---|---|
| `fullnameOverride` | `datausa-pytesseract` | Name of the Deployment, Service, ConfigMap, etc. |
| `image.repository` | `""` | **Required.** Full image repository, no tag. CI supplies it. |
| `image.digest` | `""` | `sha256:...`; wins over `tag`. CI supplies it. |
| `image.tag` | `""` | Fallback; defaults to `Chart.appVersion` (`0.4.0`). |
| `imagePullSecrets` | `[{name: regcred}]` | Set to `[]` for a public registry. |
| `replicaCount` | `1` | Ignored when `autoscaling.enabled`. |
| `service.port` | `7777` | Also the container port. |
| `existingSecret` | `datausa-pytesseract-db` | Secret with `TESSERACT_BACKEND`, loaded non-optionally via `envFrom`. |
| `existingSecrets` | `[]` | Extra Secrets, e.g. one with `TESSERACT_DEBUG_TOKEN` or `TESSERACT_CACHE`. |
| `configMap` | see `values.yaml` | Non-secret env vars. Never credentials. `TESSERACT_CACHE` is unset (in-memory default). |
| `env` | `[]` | Extra env entries; may use `valueFrom.secretKeyRef`. |
| `resources` | requests `1 CPU / 2Gi`, limits `2 CPU / 4Gi` | Adjust to the namespace quota and real load. |
| `startupProbe` | HTTP `/`, 15 min budget | The app loads all schemas at startup. |
| `readinessProbe` / `livenessProbe` | HTTP `/` | `/` returns a 302, which probes treat as success. |
| `autoscaling` | disabled | CPU-based HPA when enabled. |
| `ingress.enabled` | `true` | |
| `ingress.className` | `nginx` | Community ingress-nginx on the platform. |
| `ingress.annotations` | proxy timeouts and 16m body | No TLS or CORS annotations. |
| `ingress.hosts` | `[]` | **Required when ingress is enabled.** Use `{host, paths:[{path, pathType}]}`. |
| `networkPolicy.enabled` | `true` | Keeps the namespace's default-deny intact. |
| `networkPolicy.ingress` | ingress-nginx → 7777 | |
| `networkPolicy.egress` | `[]` | Database egress normally comes from `new-app-db.sh`. |

## Secret contract

The chart creates no Secrets and fails if neither `existingSecret` nor
`existingSecrets` is set.

| Secret | Keys | Created by |
|---|---|---|
| `datausa-pytesseract-db` | `TESSERACT_BACKEND` (plus `TESSERACT_DATABASE_URL`, `CLICKHOUSE_*`) | `new-app-db.sh <ns> datausa-pytesseract ch` |
| optional auth Secret | `TESSERACT_DEBUG_TOKEN` (fixed debug token) or `TESSERACT_CACHE` (Redis DSN) | You, from a hidden prompt |

`TESSERACT_DEBUG_TOKEN` is optional: `docker-entrypoint.sh` generates a random
one when it is missing. If you provide it, put it in a Secret referenced by
`existingSecrets`, never in a values file or ConfigMap.

If the ClickHouse database is on the node, `new-app-db.sh` also opens the
namespace's egress to the database ports. If `TESSERACT_BACKEND` points outside
that path, add the destination to `networkPolicy.egress`.

## Install on the on-prem platform

All commands that touch the cluster run on the K3s node unless stated
otherwise.

1. **Namespace** (skip if it already exists):

   ```sh
   sudo ./scripts/new-app-namespace.sh datausa-dev datausa
   ```

   The default quota is 4 CPU / 8Gi. One replica of this chart requests
   1 CPU / 2Gi. Raise the quota before scaling further.

2. **Registry pull Secret** (copy the shared one; do not create a second
   account):

   ```sh
   sudo ./scripts/check-shared.sh
   sudo ./scripts/new-regcred.sh datausa-dev --from-namespace <namespace-with-regcred>
   ```

3. **Database**:

   ```sh
   sudo ./scripts/new-app-db.sh datausa-dev datausa-pytesseract ch
   ```

   This creates the ClickHouse database and `datausa-pytesseract-db`, whose
   `TESSERACT_BACKEND` key the chart loads. Add an optional Secret for a fixed
   debug token or Redis DSN only if needed.

4. **Values file**:

   ```sh
   sudo install -d -m 0755 /etc/datawheel
   sudo install -m 0600 /dev/null /etc/datawheel/values-datausa-pytesseract.yaml
   sudo nano /etc/datawheel/values-datausa-pytesseract.yaml
   ```

   Start from [`values-onprem.example.yaml`](values-onprem.example.yaml) and
   replace every `<placeholder>`.

5. **Deploy**:

   ```sh
   sudo helm upgrade --install datausa-pytesseract ./helm -n datausa-dev \
     --kubeconfig /etc/rancher/k3s/k3s.yaml \
     -f /etc/datawheel/values-datausa-pytesseract.yaml \
     --set image.digest=sha256:<digest> \
     --atomic --wait --timeout 20m
   ```

   The first start loads every schema and can take minutes. The startup probe
   allows up to 15 minutes.

6. **Public name**: create the DNS record and the hercules vhost (see below).

## CI deploys

The repository workflow `.github/workflows/deploy-onprem.yml` builds on the
self-hosted `caleuche-tailscale` runner, pushes to the GCP Artifact Registry
`.../development` repository with `GCP_SA_KEY`, and deploys by digest with the
cluster-owned values read from a ConfigMap and passed to Helm last.

It uses the `orion-development` GitHub Environment, namespace `datausa-dev`,
release `datausa-pytesseract`, and ConfigMap `datausa-pytesseract-values`. The
deploy job needs the environment secret `K8S_DEPLOYER_TOKEN` and the variables
`K3S_API_HOST` and `K3S_CA_DATA`; the build reuses `GCP_SA_KEY` and the `GCP_*`
variables already used by the other workflows. The image repository is set by
the workflow (`--set image.repository=$IMAGE`), so the ConfigMap only needs
trust decisions: host, config, and network policy egress.

Create the ConfigMap after every change to the values file:

```sh
sudo k3s kubectl -n datausa-dev create configmap datausa-pytesseract-values \
  --from-file=values.yaml=/etc/datawheel/values-datausa-pytesseract.yaml \
  --dry-run=client -o yaml | sudo k3s kubectl apply -f -
```

Use this chart's keys (`configMap`, `ingress.hosts[]`, `existingSecret`/
`existingSecrets`), not the newer `templates/app-chart` keys (`config`,
`ingress.host`, `imagePullSecret`), which this chart ignores.

The deploy identity is the namespace's `deployer` ServiceAccount token. The
platform template uses `--timeout 5m`; the first rollout loads every schema and
can exceed that, so the workflow uses `20m` and `--history-max 3` (Helm release
Secrets count against the namespace quota).

## Hercules vhost responsibilities

The chart stops at the cluster ingress. On hercules, the vhost must:

- proxy to `http://<node-ip>:30080` with `proxy_set_header Host $host`;
- terminate TLS and obtain the certificate with certbot;
- add the CORS headers the old vhost provided, or handle CORS in the app;
- optionally deny `/ui` (`location ~ ^/ui(/.*)?$ { deny all; return 403; }`);
- optionally keep the old proxy cache. That is not part of this chart.

A `404` from the ingress means the host has no matching `Ingress` yet. A
`502/504` usually means the pod is not ready or the NetworkPolicy does not
allow ingress-nginx.

## Verify

```sh
curl -sSI https://<app-host>/            # expect 302 to /ui/
curl -sSI https://<app-host>/robots.txt  # expect 200
sudo k3s kubectl -n datausa-dev get pods,svc,ingress,networkpolicy
sudo k3s kubectl -n datausa-dev logs deploy/datausa-pytesseract --tail=100
```

The app logs `App is ready to accept connections` after startup. Check the
environment without printing values:

```sh
sudo k3s kubectl -n datausa-dev exec deploy/datausa-pytesseract -- sh -c \
  'env | cut -d= -f1 | sort'
```

Negative checks: from another namespace, the Service must be unreachable; a
privileged pod must be rejected by Pod Security admission.

## Upgrade and rollback

```sh
sudo helm history datausa-pytesseract -n datausa-dev --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm rollback datausa-pytesseract <revision> -n datausa-dev --kubeconfig /etc/rancher/k3s/k3s.yaml
```

Changing a Secret does not restart the pod; after changing one, run:

```sh
sudo k3s kubectl -n datausa-dev rollout restart deploy/datausa-pytesseract
```

Changing the ConfigMap does restart the pod because of the `checksum/config`
annotation. A new image digest also triggers a rollout.

## Local validation

```sh
helm lint ./helm -f helm/values-onprem.example.yaml \
  --set image.repository=example.com/datausa-pytesseract

helm template datausa-pytesseract ./helm -n datausa-dev \
  -f helm/values-onprem.example.yaml \
  --set image.repository=example.com/datausa-pytesseract \
  --set image.digest=sha256:0000
```

Inspect the rendered `securityContext`, `envFrom`, probes, `Ingress` and
`NetworkPolicy` before deploying.
