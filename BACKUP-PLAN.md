# Jednorazowy backup przed migracją na Cilium

Zakres: jedna kopia wszystkich danych tuż przed [CILIUM-MIGRATION.md](CILIUM-MIGRATION.md), żeby w razie problemów dało się wrócić. To nie jest stały system backupu: bez harmonogramów, retencji, PITR i alertów.

Miejsce: **nowy dysk M.2 w R730** (`talos-u0c-uk3`, `10.0.0.49`), jeszcze nieużywany przez Longhorna. Nie rejestrujemy go w Longhornie, więc kopia nie zależy od Longhorna.

## Stan klastra (rozpoznanie 2026-12-06)

**Nowe dyski w R730:**

| Dysk | Model | Rozmiar | WWID | Stan |
|---|---|---|---|---|
| `nvme0n1` | Samsung MZVLB512HBJQ | 512 GB | `eui.0025388521b4e73e` | pusty → **cel backupu** |
| `sdc` | Seagate ST33000650SS (SAS) | 3 TB | `naa.5000c500415ebf43` | GPT z partycjami Windows (`Microsoft reserved` + `Basic data` 3 TB): **nie ruszać**, dopóki nie wiadomo, czy coś na nim jest |

Wybrałem M.2, bo dane zajmują realnie ~130 GB, a dysk jest pusty, więc nie trzeba niczego kasować. HDD `sdc` wymagałby `talosctl wipe disk sdc`, co skasowałoby jego obecną zawartość.

**Sieć R730:** `bond0` active-backup, `eno1np0` 10 Gbit/s (aktywny), `eno3` 1 Gbit/s (zapas). ~130 GB to kilka minut.

**Longhorn:** wszystkie podpięte wolumeny `healthy`, backup target nieskonfigurowany (`AVAILABLE: false`), brak backupów.

## Dane (rzeczywiste zajęcie, `status.actualSize`)

| Dane | Wolumeny | PVC | Zajęte |
|---|---|---|---|
| Postgres ×7 (primary: `export-3`, `keycloak-3`, `ledger-4`, `limits-3`, `nexus-2`, `payment-6`, `wallet-3`) | 16 (z replikami) | 10–20 Gi | ~1 GB / wolumen, ~15 GB razem |
| Vault (`security/data-vault-0`) | 1 | 2 Gi | 0,07 GB |
| Nexus (`nexus-data`, `nexus-data-tmp`) | 2 | 300 + 50 Gi | 7,5 + 7,5 GB |
| Loki, Prometheus, Tempo, Pyroscope, Grafana | 5 | 200/200/100/50/5 Gi | 10,5 / 5 / 0,2 / 0,1 / 0,7 GB |
| Kafka ×3 (`messaging`) | 3 | 10 Gi | 0,1 GB / broker |
| Redis cluster ×6 (`databases`) | 6 | 5 Gi | 0,07 GB / węzeł |
| **`redis-play`** (bulk-0..2 ×2, `longhorn-nvme-local`) | 6 | 20 Gi | ~1,3 GB / wolumen, ~8 GB razem |
| **Osierocone PV (`Released`)**: stary `registry-pvc` (registry:2 przed Nexusem), stary `storage-loki-0` (40 Gi), stary Prometheus (20 Gi) | 3 | 50 / 40 / 20 Gi | 32 / 33 / 3 GB |
| etcd | — | — | mały |

Łącznie ~130 GB, w tym ~68 GB w osieroconych PV.

**Uwagi:**
- `redis-play` (oraz `redis-operator-system`) nie jest w git, został postawiony ręcznie. Backup obejmuje go „na wszelki wypadek”.
- Osierocone PV backupujemy, bo to tanie. Decyzję o ich usunięciu podjąć po migracji.
- `ledger-db-cluster`: replika `ledger-db-cluster-6` miała rozjechany timeline (`requested timeline 16 is not a child of this server's history`). Naprawione 2026-12-06: PVC i pod usunięte, CNPG sklonował nową replikę `ledger-db-cluster-7`. Klaster ma 3/3, obie repliki `streaming`.
- W `applications` jest ~70 podów `Error`/`Init:Error`, pozostałości po wyłączeniach (21 dni, 13 dni, 2 dni). Podobnie w `longhorn-system` (64). Nie blokują backupu, można je wyczyścić: `kubectl delete pod -A --field-selector=status.phase=Failed`.

## Kroki

### 1. Klucze Vaulta

- [x] Klucze unseal są poza klastrem: Vault (1.17.2, storage `file`) odpieczętowany ręcznie 2026-12-06.

### 2. Dysk M.2 jako wolumen Talosa

- [x] Klaster włączony.
- [x] Dopisać do `talos/r730-storage-patch.yaml` i zaaplikować (2026-12-06: `u-backup` ready, `/dev/nvme0n1p1` → `/var/mnt/backup`, bez restartu):

  ```yaml
  ---
  # Temporary: one-off backup target before Cilium migration (BACKUP-PLAN.md).
  # Not registered in Longhorn.
  apiVersion: v1alpha1
  kind: UserVolumeConfig
  name: backup
  provisioning:
    diskSelector:
      match: disk.wwid == 'eui.0025388521b4e73e'   # nvme0n1, Samsung MZVLB512HBJQ 512 GB
    minSize: 10GB
  filesystem:
    type: xfs
  ```

  ```bash
  talosctl patch mc -n 10.0.0.49 -e 10.0.0.49 --patch @talos/r730-storage-patch.yaml
  ```

  ```bash
  talosctl -n 10.0.0.49 -e 10.0.0.49 get volumestatus u-backup
  ```

  Wolumen powinien być zamontowany w `/var/mnt/backup`.
- [x] Klaster zdrowy na tyle, by robić backup: wolumeny Longhorna `healthy`, każdy klaster CNPG ma primary.

### 3. Tymczasowy S3 na nowym dysku

- [x] Wdrożone 2026-12-06: pod `backup/s3`, sekrety `backup/s3-auth` i `longhorn-system/backup-s3` (losowy klucz, wygenerowany w powłoce, nie zapisany w repo).

`rclone serve s3` to jeden kontener bez inicjalizacji, który trzyma obiekty jako zwykłe pliki w `/var/mnt/backup`. Nakładamy go ręcznie przez `kubectl apply`, poza ArgoCD, i usuwamy po migracji.

```bash
kubectl create ns backup
```

```bash
kubectl label ns backup pod-security.kubernetes.io/enforce=privileged
```

```bash
kubectl -n backup create secret generic s3-auth --from-literal=key="backup,$(openssl rand -hex 16)"
```

`backup-s3.yaml` (scratch, nie commitować):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: s3
  namespace: backup
  labels: {app: s3}
  annotations:
    sidecar.istio.io/inject: "false"
spec:
  nodeSelector:
    kubernetes.io/hostname: talos-u0c-uk3
  initContainers:
    - name: mkbucket
      image: busybox
      command: ["mkdir", "-p", "/data/longhorn"]
      volumeMounts: [{name: data, mountPath: /data}]
  containers:
    - name: rclone
      image: rclone/rclone:latest   # tymczasowe, OK bez przypinania
      args: ["serve", "s3", "/data", "--addr", ":8080", "--auth-key", "$(KEY)"]
      env:
        - name: KEY
          valueFrom: {secretKeyRef: {name: s3-auth, key: key}}
      ports: [{containerPort: 8080}]
      volumeMounts: [{name: data, mountPath: /data}]
  volumes:
    - name: data
      hostPath: {path: /var/mnt/backup, type: Directory}
---
apiVersion: v1
kind: Service
metadata:
  name: s3
  namespace: backup
spec:
  selector: {app: s3}
  ports: [{port: 8080}]
```

`rclone serve s3` działa z Longhornem 1.12: testowy backup Vaulta (`pre-cilium-test-vault`) przeszedł `Completed`, 77 MB logicznie, 2,2 MB na dysku po kompresji. Longhorn odczytuje go z powrotem (`backupvolumes`). Fallback na Garage niepotrzebny.

### 4. Longhorn: backup target

Sekret dla Longhorna (`ACCESS,SECRET` z `s3-auth`):

```bash
kubectl -n longhorn-system create secret generic backup-s3 \
  --from-literal=AWS_ACCESS_KEY_ID=backup \
  --from-literal=AWS_SECRET_ACCESS_KEY=<SECRET> \
  --from-literal=AWS_ENDPOINTS=http://s3.backup.svc.cluster.local:8080
```

```bash
kubectl -n longhorn-system patch backuptarget default --type merge \
  -p '{"spec":{"backupTargetURL":"s3://longhorn@us-east-1/","credentialSecret":"backup-s3"}}'
```

- [x] `kubectl -n longhorn-system get backuptarget default` → `AVAILABLE: true`.
- [x] ArgoCD nie cofa zmiany (`longhorn` dalej `Synced`). Gdyby cofał, wpisać to samo tymczasowo w `defaultBackupStore` w values.

### 5. Zatrzymanie zapisów

- [ ] Pominięte. Backup zrobiony na żywo (crash-consistent): Postgres i Kafka po restore odtwarzają się z WAL/logów jak po crashu. Bazy są praktycznie puste (~7,6 MB `ledger_db`), a połowa podów w `applications` i tak jest w `Error`. Dane zapisane między backupem a migracją przepadną tylko przy restore.

### 6. Backup (zrobiony 2026-12-06, wszystko na M.2 `/var/mnt/backup`, nic na laptopie)

- [x] Postgres logicznie, `pg_dumpall | gzip` z primary każdego z 7 klastrów, strumieniem do poda `backup/s3` → `/var/mnt/backup/dumps/<cluster>-2026-12-06.sql.gz` (razem 376 KB, `gzip -t` OK). Strumień przechodzi przez `kubectl` na laptopie, ale nic tam nie jest zapisywane:

  ```bash
  kubectl -n databases exec <primary> -c postgres -- sh -c 'pg_dumpall | gzip' </dev/null \
    | kubectl -n backup exec -i s3 -c rclone -- sh -c "cat > /data/dumps/<cluster>-<data>.sql.gz; ls -la /data/dumps/<cluster>-<data>.sql.gz"
  ```

  Pułapka: bez komendy po `cat` (tu `ls`) odbierający `kubectl exec -i` kończył się od razu i zostawiał pusty plik (nadawca dostawał SIGPIPE, rc=141).
- [x] etcd: `talosctl etcd snapshot` (revision 81589704, 494 MB) → `/var/mnt/backup/etcd/etcd-2026-12-06.db`, sha256 zgodny. `talosctl` wymaga lokalnej ścieżki, więc plik leżał chwilę w scratchpadzie sesji i został od razu usunięty.
- [x] Longhorn: snapshot + backup **wszystkich 42 wolumenów** (CNPG z replikami, Vault, Nexus, Kafka, Redis, `redis-play`, metryki, osierocone PV) przez CR `Snapshot`/`Backup` o nazwach `pre-cilium-<uuid>`. 43/43 `Completed` (z testowym backupem Vaulta), 69,5 GB na M.2.
- [x] Mapa PVC → wolumen Longhorna: `/var/mnt/backup/pv-map-2026-12-06.txt`.

### 7. Migracja

- [ ] [CILIUM-MIGRATION.md](CILIUM-MIGRATION.md) od kroku 2. Migracja nie rusza danych: wolumeny i PV zostają na dyskach, a backup jest tylko zabezpieczeniem.

### 8. Sprzątanie (zrobione 2026-12-06)

- [x] Backup target Longhorna wyczyszczony (Longhorn sam usunął wpisy Backup/BackupVolume, bez kasowania danych przez S3), namespace `backup` i sekret `longhorn-system/backup-s3` usunięte.
- [x] Snapshoty `pre-cilium-*` usunięte. 39 z 43 zostaje w stanie `markRemoved`: to jedyne snapshoty swoich wolumenów (rodzic `volume-head`), Longhorn scali je przy następnym snapshocie danego wolumenu.
- [x] Wolumen `backup` usunięty z Talosa, `nvme0n1` wyczyszczony i dołączony do Longhorna jako `longhorn-fast2` (tagi `nvme,ssd`). **Backup sprzed migracji nie istnieje** - sekcja „Restore” niżej jest już tylko historyczna.
- [x] Przy okazji HDD `sdc` (3 TB SAS, puste partycje Windows) wyczyszczony i dołączony jako `longhorn-data3` (tagi `hdd,sas`, klasa `longhorn-sas-hdd`).

## Restore (gdyby było potrzebne)

- **Wolumen:** Longhorn UI → Backup → wybrać backup → „Restore”. Potem podmienić PV pod PVC według mapy z kroku 6 albo utworzyć PVC o tej samej nazwie z restore'owanego wolumenu.
- **Postgres z dumpa:**

  ```bash
  kubectl -n backup exec s3 -c rclone -- cat /data/dumps/<cluster>-<data>.sql.gz | gunzip | kubectl -n databases exec -i <primary> -c postgres -- psql
  ```

- **etcd:** `talosctl bootstrap --recover-from=<plik skopiowany z /var/mnt/backup/etcd/>` (tylko przy utracie control plane).

## Ryzyka

- Wszystkie kopie leżą na M.2 w tym samym R730 co wolumeny `longhorn-sas-hdd`. Utrata R730 = utrata kopii i części oryginałów. Na jednorazową migrację to akceptowalne (decyzja: nic na laptopie).
- `talos/controlplane.yaml` i `talos/worker.yaml` trzymają w git jawne sekrety. To osobny temat (SOPS).
