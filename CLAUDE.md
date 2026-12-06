# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

GitOps repo for the "Titan" homelab Kubernetes cluster (Talos Linux + ArgoCD, App-of-Apps pattern). There is no build/lint/test toolchain — this repo is pure Kubernetes/Helm/Kustomize YAML, applied by ArgoCD reconciliation, not by CI commands run locally. "Testing" a change means committing/pushing and watching ArgoCD sync, or applying manifests directly with `kubectl`/`talosctl`/`helm template` to dry-run.

## Cluster facts

| Property | Value |
|---|---|
| OS | Talos Linux |
| GitOps | ArgoCD (App-of-Apps) |
| CNI | Cilium 1.20 (`bootstrap/cilium-app.yaml`), kube-proxy replacement - no kube-proxy, no Flannel (Talos `cni: none`, `proxy.disabled: true`) |
| Ingress | ingress-nginx |
| TLS | cert-manager, self-signed homelab CA (two-step chain: selfsigned-bootstrap-issuer → homelab-ca-issuer) |
| Storage | Longhorn (`numberOfReplicas: 1`, iSCSI-attach - cross-node volume access; OpenEBS hostpath fully decommissioned) |
| LB | MetalLB, L2 mode, `10.0.0.200–10.0.0.254` |
| Registry | Sonatype Nexus Repository (Community), docker connector at `registry.homelab` (project-prefixed: `registry.homelab/library/<service>:latest`), also hosts Maven/npm/Go(proxy)/Cargo artifacts — UI at `nexus.homelab` |

## Architecture — App-of-Apps

`bootstrap/` holds ArgoCD `Application` manifests. The root `infra` Application watches `bootstrap/`, so anything committed there is auto-discovered and synced — no separate registration step. From there:

```
infra Application (watches bootstrap/)
 ├── cilium, certmanager, metallb, metallb-config, longhorn, docker-storage, homepage, cluster-config, istio, chaos-mesh (direct infra apps)
 ├── databases-app.yaml   → watches databases/  (CNPG, Redis, Kafka, pgAdmin, RedisInsight, Kafka UI)
 ├── applications-app.yaml → watches workloads/ (business microservices)
 └── metrics-app.yaml     → deploys the observability stack (own Helm chart in metrics/)
```

To add a new top-level component: create `bootstrap/<name>-app.yaml` (ArgoCD `Application` resource, template in `bootstrap/README.md`) and push — no other wiring needed.

Each of `bootstrap/`, `infrastructure/`, `databases/`, `workloads/`, `metrics/`, `talos/` has its own README with component-level detail; read the relevant one before editing that directory.

## Workloads (`workloads/`)

Spring Boot microservices, one YAML file per service (`<service>.yaml`) containing Deployment + Service + ServiceMonitor + Ingress. Images come from `registry.homelab/library/<service-name>:latest` (Nexus's Docker hosted repo, project-prefixed), `imagePullPolicy: Always`.

Services: `payment-service` (8080), `wallet-service` (8081), `ledger-service` (8082), `export-batch-service` (8083), `mock-regulatory-service` (8084) — each at `<name>.homelab`.

Every service Deployment uses an init container to fetch OTel + Pyroscope agent JARs onto a shared `emptyDir`, activated via `JAVA_TOOL_OPTIONS`:
- traces → `tempo.monitoring.svc.cluster.local:4318` (OTLP/HTTP)
- profiles → `pyroscope.monitoring.svc.cluster.local:4040`
- metrics → scraped by Prometheus via `ServiceMonitor` (`/actuator/prometheus`, 15s)
- logs → stdout enriched with `trace_id`/`span_id`, collected by Loki

`SPRING_KAFKA_LISTENER_OBSERVATION_ENABLED=true` on every service so trace context propagates through Kafka headers. New service = copy the pattern from an existing `workloads/<service>.yaml`; the `applications-app.yaml` ArgoCD app auto-syncs new files in this directory, no bootstrap change needed. Optionally register in `infrastructure/homepage/config/services.yaml` for the dashboard.

`workloads/tests/` holds Argo Workflows chaos/resilience test templates (per-service failure injection: auth, fraud, fx, limits, sanctions, ledger, Kafka, Redis, etc.) — these are the closest thing this repo has to an integration test suite, run via Argo Workflows/Chaos Mesh, not locally.

## Observability signal flow (`metrics/`)

Local Helm chart deploying kube-prometheus-stack + Loki + Tempo + Pyroscope + metrics-server. Grafana is pre-wired with cross-signal correlation:
- Trace → Logs: Tempo span opens Loki filtered by `trace_id` (regex `trace_id=([0-9a-fA-F]+)`)
- Trace → Profiles: Tempo span links to Pyroscope by `service.name`
- Logs → Traces: Loki derived field → Tempo

Dashboards are JSON files under `metrics/dashboards/<folder>/`, packaged into a ConfigMap by `templates/dashboards-cm.yaml` via Helm range loop, picked up by the Grafana sidecar automatically (no Grafana restart). To add one: export JSON from Grafana, drop it in the matching subfolder, push.

Also provisioned: JSON-API Grafana data sources hitting each microservice's actuator endpoints directly, and a Kafka data source for topic/consumer-group dashboards.

## Manual prerequisites (not managed by ArgoCD)

Several namespaces and Secrets must exist **before** the relevant ArgoCD app first syncs — ArgoCD does not create them. See root `README.md` for the full bootstrap script and verification loop. Key ones:
- Namespaces `databases`, `messaging`, `chaos-mesh`, `longhorn-system` need `pod-security.kubernetes.io/enforce=privileged` labels set manually (the `applications` namespace is the exception — created declaratively by `cluster-config` with correct labels already).
- Secrets: `postgres-credentials` (both `databases` and `applications` namespaces), `redis-cluster-credentials`, `redisinsight-credentials`, `pgadmin-credentials`, `grafana-credentials`, `rancher-credentials`, `nexus-db-cluster-app` (in `nexus` ns — CNPG generates this in `databases`, copied over since `secretKeyRef` can't cross namespaces).

`infrastructure/applications-namespace.yaml` requires `privileged` pod security because JVM services use Java agents needing elevated container privileges.

`infrastructure/kustomization.yaml` (the `cluster-config` app's Kustomize entry point) must only include resources that have no dedicated ArgoCD Application of their own — adding one that already has an Application causes `SharedResourceWarning`.

## Talos (`talos/`)

Machine configs applied directly via `talosctl`, **not** through ArgoCD:
```bash
talosctl apply-config --nodes <NODE_IP> --file controlplane.yaml
talosctl patch mc --nodes <NODE_IP> --patch @patch-node1.yaml
talosctl upgrade --nodes <NODE_IP> --image ghcr.io/siderolabs/installer:<VERSION>
```
`talosconfig`, `controlplane.yaml`, `worker.yaml` contain TLS certs/machine secrets — treat as sensitive, do not expose contents.

## Known issues / roadmap

Security, reliability, and scaling findings for this cluster (infra + app-level) are tracked on a kanban board, not in this repo: `~/coba/bpmn_codegen/titan-gitops/Titan-Gitops.md`. Check it for open TODOs (critical/high/medium severity) before assuming a gap is unknown — several open items reference specific files in this repo (e.g. `workloads/values.yaml` image tags, `workloads/templates/deployment.yaml` missing probes, `workloads/templates/vault-secrets.yaml` coverage).

## Gotchas worth knowing

- **Cilium enforces NetworkPolicies** (Flannel never did - `kubeNetworkPoliciesEnabled: false`). Chart-shipped policies in `argocd`, `longhorn-system`, `messaging` (Strimzi), `databases` (Redis), `security` (Keycloak operator) are now live. Known side effect: Prometheus can't scrape Keycloak's Istio sidecar metrics (port 15020, `titan-keycloak-network-policy`). When something can't connect, check `cilium-dbg monitor --type drop` in the node's cilium agent before blaming the app.
- **Cilium + Istio sidecars + istio-cni**: `cni.exclusive: false` (or Cilium deletes istio-cni's chained conflist entry) and `socketLB.hostNamespaceOnly: true` (or KPR's socket LB bypasses the sidecar's iptables redirect) in `bootstrap/cilium-app.yaml` are load-bearing - don't drop them.
- **Host -> ClusterIP**: containerd pulls `registry.homelab` via ClusterIP `10.96.100.2`; without kube-proxy that only works through Cilium's host-namespace socket LB. If Cilium is down, nodes can't pull from Nexus - Cilium's own images come from `quay.io` for that reason (never mirror them through Nexus).

- **ArgoCD + Helm `pre-upgrade`/`pre-install` hooks on a brand-new install**: ArgoCD doesn't distinguish "fresh install" from "upgrade" the way native Helm does — a chart's `pre-upgrade` hook (e.g. Longhorn's) fires even on first sync, and can race ahead of normal (non-hook) resources like its own `ServiceAccount`/RBAC that only get created in the main `Sync` phase. Hit this exactly with `longhorn-app.yaml`'s `pre-upgrade` Job (`serviceaccount not found`, then a PodSecurity block once that was fixed). If a new chart's install gets stuck on a hook Job failing with a missing-permissions error, this ordering issue is the first thing to check — don't assume the chart or your values are broken.
- **Redis images**: use the `bitnamilegacy` repo (both cluster and Prometheus exporter) — Bitnami moved older images there after an image-policy change; plain `bitnami/` refs for these versions fail to pull.
- **Registry trust**: Talos container runtime (`talos/worker.yaml`/`controlplane.yaml`'s `registries.mirrors`/`registries.config`) trusts `registry.homelab` without public TLS verification, mirrored directly to Nexus's docker connector at the fixed ClusterIP `10.96.100.2:8082` (plain HTTP internally) — don't assume standard cert validation applies there. Nexus requires a project prefix on every image path (`library/<service>`); a bare `registry.homelab/<service>` ref 404s.
- **istiod + STRICT mTLS on `security` namespace**: istiod has no sidecar of its own, so a namespace-wide `STRICT` `PeerAuthentication` there also blocks istiod's own plain-HTTP JWKS fetch from Keycloak — it silently falls back to a fake JWKS, breaking JWT verification everywhere until noticed. `infrastructure/istio/keycloak-mtls-exception.yaml` carves out a `PERMISSIVE` exception on Keycloak's port 8080 (JWKS is public data, safe to loosen) while keeping everything else `STRICT`. Don't remove it without re-adding an equivalent exception, and watch for the same class of bug if `STRICT` mTLS is ever applied to another namespace istiod needs to reach directly (not through a sidecar).
