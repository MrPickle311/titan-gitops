# Plan migracji: Flannel + kube-proxy → Cilium

## Stan obecny

| Element | Wartość | Źródło |
|---|---|---|
| CNI | Flannel (bundlowany przez Talos), `kubeNetworkPoliciesEnabled: false` | `talos/controlplane.yaml`, `talos/worker.yaml` (`cluster.network.cni`) |
| kube-proxy | włączony, `registry.k8s.io/kube-proxy:v1.35.0` | `cluster.proxy` |
| Pod CIDR / Service CIDR | `10.244.0.0/16` / `10.96.0.0/12` | `cluster.network` |
| Istio | tryb sidecar + `istio-cni` (chained plugin, `nativeNftables: true`), `ENABLE_NATIVE_SIDECARS` | `infrastructure/istio/istio-cni.yaml`, `istiod.yaml` |
| LoadBalancer | MetalLB L2, `10.0.0.200–10.0.0.254` | `bootstrap/metallb*-app.yaml` |
| NetworkPolicy | brak (`infrastructure/network-policies/` pusty) | — |
| KubePrism | włączony, port `7445` | `machine.features.kubePrism` |
| hostDNS | `forwardKubeDNSToHost: true` | `machine.features.hostDNS` |
| Registry | containerd → `registry.homelab` → ClusterIP `10.96.100.2:8082` (Nexus) | `machine.registries` |

Uwaga: komentarz w Talos configu o „Calico (policy-only mode)” jest nieaktualny — Calico nie ma nigdzie w repo.

## Podejście

Migracja **w miejscu, z oknem przestoju** (homelab — kilka minut downtime akceptowalne). Odrzucona alternatywa: live migration z dual-overlay (`CiliumNodeConfig`, osobny pod CIDR, drain węzeł po węźle) — dużo złożoności za mały zysk.

**Problem kury i jajka:** ArgoCD działa na sieci podów, więc Cilium instalujemy najpierw ręcznie przez `helm`, a dopiero potem przejmujemy release w ArgoCD tymi samymi values.

## Wykonanie (2026-12-06)

Migracja zrobiona w miejscu, Cilium 1.20.5. Kolejność: pre-pull obrazów z `quay.io` na 4 węzły → `talos/cilium-patch.yaml` na wszystkie węzły (bez restartu) → usunięcie DaemonSetów/RBAC Flannela i kube-proxy → `helm install` → restart węzłów po kolei: `sad-s24` (test), `u0c-uk3`, `wdp-fwu`, control plane `sie-ons` na końcu.

Obserwacje:
- Konfliktu VXLAN 8472 z `flannel.1` przed restartem nie było; Cilium wstał od razu.
- Między instalacją a restartem `istio-cni` był niegotowy na nierestartowanych węzłach (readiness do IP poda: `no route to host`) - stan mieszany, znika po restarcie.
- Pody na control plane startowały kilka minut dłużej (Longhorn attach zwracał 500, dopóki instance-manager na CP nie wstał).
- Kafka (KRaft) restartowała się, dopóki wszystkie 3 brokery nie były na nowej sieci - potem sama się zebrała.
- Aplikacje w `ImagePullBackOff`, dopóki Nexus nie wstał (czekał na `nexus-db-cluster` na CP) - potem same ponowiły pull.
- **Cilium zaczął egzekwować istniejące NetworkPolicy** z chartów (ArgoCD, Longhorn, Strimzi, Redis, Keycloak operator), których Flannel nie egzekwował. Jedyny zaobserwowany skutek: Prometheus → Keycloak `:15020` (metryki sidecara) `Policy denied`.
- Cilium wybrał dla control plane IP `10.0.0.52` (adres `/24` z DHCP), a kubelet zgłasza `10.0.0.50` (`/32`). Ruch działa (ping/pod-network OK), ale `cilium-health` pokazuje CP jako `unknown`. Do ewentualnego uporządkowania.

Do zrobienia poza migracją (problemy sprzed migracji):
- `wallet-service`: wisi na `Waiting for changelog lock` (zablokowany lock Liquibase w bazie wallet).
- Vault po restarcie węzła jest zapieczętowany - odpieczętować ręcznie.
- ~140 martwych podów (`Error`/`Completed`) z poprzednich wyłączeń.

## Kroki

### 1. Backup

- [x] Jednorazowy backup według [BACKUP-PLAN.md](BACKUP-PLAN.md) (kroki 1–6): wszystkie wolumeny Longhorna na nowy dysk M.2 w R730, `pg_dumpall` i snapshot etcd też na M.2.

### 2. Obrazy Cilium spoza Nexusa

containerd pobiera `registry.homelab` przez ClusterIP `10.96.100.2`. Między usunięciem kube-proxy a startem Cilium ClusterIP jest martwy → Nexus nieosiągalny.

- [x] Obrazy Cilium (`quay.io/cilium/*`) muszą przyjść bezpośrednio z `quay.io`, nie przez mirror.
- [x] Najlepiej pre-pull na każdym węźle przed oknem przestoju.

### 3. Patch Talosa (wszystkie węzły: control plane + workery)

`talos/cilium-patch.yaml`:

```yaml
cluster:
  network:
    cni:
      name: none
  proxy:
    disabled: true
```

```bash
talosctl patch mc --nodes <NODE_IP> --patch @cilium-patch.yaml
```

### 4. Usunięcie starych komponentów

Talos nie usuwa sam wcześniej wdrożonych manifestów:

```bash
kubectl -n kube-system delete ds kube-flannel kube-proxy
kubectl -n kube-system delete cm kube-flannel-cfg kube-proxy
```

### 5. Instalacja Cilium (ręcznie, helm)

```bash
helm repo add cilium https://helm.cilium.io
helm install cilium cilium/cilium -n kube-system -f cilium-values.yaml
```

`cilium-values.yaml`:

```yaml
ipam:
  mode: kubernetes            # zostaje 10.244.0.0/16 z podCIDR węzłów
kubeProxyReplacement: true
k8sServiceHost: localhost     # KubePrism
k8sServicePort: 7445
cgroup:
  autoMount: {enabled: false}
  hostRoot: /sys/fs/cgroup
securityContext:
  capabilities:
    ciliumAgent: [CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID]
    cleanCiliumState: [NET_ADMIN,SYS_ADMIN,SYS_RESOURCE]
# Istio sidecar + istio-cni:
cni:
  exclusive: false            # nie usuwaj konfiguracji chained plugin istio-cni
socketLB:
  hostNamespaceOnly: true     # wymagane przy sidecarach Istio z KPR
# Talos hostDNS forwardKubeDNSToHost:
bpf:
  hostLegacyRouting: true
```

### 6. Restart węzłów (po jednym)

- [x] Reboot każdego węzła — czyści reguły iptables po Flannelu i kube-proxy.
- [x] Wszystkie pody wstają z siecią Cilium; pody z Istio ponownie przechodzą przez istio-cni.
- [x] Control plane (pojedynczy) na końcu.

### 7. Weryfikacja

```bash
cilium status --wait
```

```bash
cilium connectivity test
```

Ręcznie:

- [x] Pull obrazu z `registry.homelab` (ClusterIP `10.96.100.2` z host namespace).
- [x] MetalLB przydziela IP z puli, ingress-nginx / Istio gateway osiągalne z LAN.
- [x] Weryfikacja JWT przez Keycloak (istiod → JWKS, wyjątek PERMISSIVE w `keycloak-mtls-exception.yaml`).
- [ ] Przepływ wiadomości przez Kafkę, propagacja trace context. (Brokery 3/3 i kworum KRaft OK, LB 9094 osiągalne; end-to-end nietestowane.)
- [x] Longhorn: attach wolumenu na innym węźle (iSCSI). (Wszystkie wolumeny wróciły `healthy` po restartach, 7/7 klastrów CNPG zdrowych.)
- [ ] Workflow chaos z `workloads/tests/` (Chaos Mesh network chaos).
- [ ] Observability: Prometheus scrape, Loki, Tempo, Pyroscope. (Pody działają; scrape metryk Istio z Keycloaka blokowany przez NetworkPolicy - patrz niżej.)

### 8. Przejęcie przez GitOps i sprzątanie

- [x] `bootstrap/cilium-app.yaml` — ArgoCD `Application` (chart `cilium`, ta sama wersja i values co w kroku 5), żeby ArgoCD adoptował release.
- [x] Zaktualizować `talos/controlplane.yaml` i `talos/worker.yaml` (`cni: none`, `proxy.disabled: true`), usunąć nieaktualny komentarz o Calico/Flannelu.
- [x] Zaktualizować `CLAUDE.md`. (README-y bez zmian - nie opisują CNI.)
- [ ] Commit + push, potem sprawdzić, że ArgoCD adoptował release `cilium` bez zmian (`Synced`, certy nie zrotowane).

## Rollback

Przywrócić `cni.name: flannel` i `proxy.disabled: false` w Talosie, `helm uninstall cilium -n kube-system`, `talosctl upgrade-k8s` (ponownie wdraża manifesty Flannel/kube-proxy), reboot węzłów.

## Poza zakresem (później)

- **Cilium LB IPAM + L2 announcements zamiast MetalLB** — MetalLB działa z KPR bez zmian; robić gdy chcemy jednego komponentu mniej.
- **Hubble** — obserwowalność ruchu.
- **NetworkPolicy / CiliumNetworkPolicy** — dopiero po ustabilizowaniu; PMT-007 pokazało, że polityki + Istio są delikatne.

## Ryzyko niezwiązane z migracją

`talos/controlplane.yaml` / `talos/worker.yaml` trzymają w git jawne sekrety (bootstrap token, klucze CA, klucz serviceAccount, secretbox). Warto przenieść do SOPS albo poza repo.
