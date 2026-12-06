# Secrets Inventory

Canonical, single-source list of every credential this cluster needs. Cross-checked against every manifest in this repo (`VaultStaticSecret` destinations vs. every `secretKeyRef` consumer) — no orphans or mismatches as of the last audit.

Update this file whenever you add a `VaultStaticSecret`, a manually-bootstrapped `Secret`, or a new consumer of an existing one. If it's not listed here, assume it'll be forgotten.

## Vault-backed (`secret/data/titan/*`, KV v2)

All read via Vault's Kubernetes auth method. Two roles exist:
- `titan-app-role` (policy `titan-app-policy`, `read` on `secret/data/titan/*`) — bound to namespaces `applications`, `security`, `monitoring`
- `titan-db-role` — bound to namespace `databases`

| Vault path | Keys | Destination secret / namespace | Consumed by | Status |
|---|---|---|---|---|
| `titan/payment-db-cluster-app` | `username`, `password` | `payment-db-cluster-app` / `applications` | `payment-service`, `webhooks-service`, `outbox-relay-service` | ✅ filled |
| `titan/wallet-db-cluster-app` | `username`, `password` | `wallet-db-cluster-app` / `applications` | `wallet-service` | ✅ filled |
| `titan/ledger-db-cluster-app` | `username`, `password` | `ledger-db-cluster-app` / `applications` | `ledger-service` | ✅ filled |
| `titan/limits-db-cluster-app` | `username`, `password` | `limits-db-cluster-app` / `applications` | `limits-service` | ✅ filled |
| `titan/export-db-cluster-app` | `username`, `password` | `export-db-cluster-app` / `applications` | `export-batch-manager`, `export-batch-listener`, `export-batch-retry-manager` | ✅ filled |
| `titan/redis-cluster-credentials` | `redis-password` | `redis-cluster-credentials` / `applications` | `payment-service`, `fx-service` | ✅ filled |
| `titan/redis-cluster-credentials` | `redis-password` | `redis-cluster-credentials` / `databases` | Redis chart itself, RedisInsight | ✅ filled |
| `titan/keycloak-db-cluster-app` | `username`, `password` | `keycloak-db-cluster-app` / `security` | `titan-keycloak` (Keycloak CR) | ✅ filled |
| `titan/keycloak-payment-service-client` | `client-secret` | `keycloak-payment-service-client` / `security` | `titan-realm` (KeycloakRealmImport, via `placeholders`) | ✅ filled |
| `titan/keycloak-admin` | `username`, `password` | `keycloak-admin-credentials` / `security` | **nothing yet** — tracking only | ✅ filled — confirmed live in Vault UI |
| `titan/grafana-credentials` | `admin-user`, `admin-password` | `grafana-credentials` / `monitoring` | kube-prometheus-stack (`existingSecret: grafana-credentials`) | ⬜ **migrated, not yet seeded** — manifest (`metrics/templates/vault-secrets.yaml`) written and dry-run validated; needs the role extension + seed commands run once, then it takes over the existing manually-created secret in place (`destination.overwrite: true`) |

## Not Vault-backed — manually created `kubectl create secret` (per root `README.md`)

These predate the Vault pattern and were never migrated. Still required before their respective ArgoCD apps sync cleanly; ArgoCD does not manage or track them.

| Secret | Namespace | Keys | Required by | Status |
|---|---|---|---|---|
| `localstack-pro-token` | `localstack` | `token` | LocalStack | 🗑️ **being removed** — LocalStack is going away, not migrating |
| `postgres-credentials` | `databases` | `postgres-password` | Bitnami Postgres chart | 🗑️ **being removed** — standalone Postgres app is going away, not migrating (per-service CNPG clusters are the real DB layer now) |
| `postgres-credentials` | `applications` | `postgres-password` | legacy — check if still referenced anywhere | 🗑️ **being removed** — same |
| `redisinsight-credentials` | `databases` | `encryption-key` | RedisInsight | ⬜ **not applicable yet** — no manifests, no ArgoCD Application; documented in `databases/README.md` as planned but never built |
| `pgadmin-credentials` | `databases` | `admin-email`, `admin-password` | pgAdmin | ⬜ **not applicable yet** — same, never built |
| `rancher-credentials` | `cattle-system` | `bootstrapPassword` | Rancher chart | ⬜ **not applicable** — `cattle-system` namespace doesn't exist on this cluster at all; this looks like a cluster imported *into* an external Rancher (only `cattle-fleet-*`/management namespaces present), not one hosting Rancher server itself. This bootstrap step in the root `README.md` is likely stale/inapplicable to this topology, not a live gap |

`grafana-credentials` moved to the Vault-backed table above — it's the only one of the original 4 actually staying. The 3 🗑️ rows should be deleted from this file (and from the root `README.md`'s manual-bootstrap script) once `postgres`/`localstack` are actually torn down — leaving them here as a reminder until then. The pgAdmin/RedisInsight/Rancher rows still aren't live gaps — those components were never built.
