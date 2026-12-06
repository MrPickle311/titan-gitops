# talos/

Talos Linux machine configuration files. Applied directly via `talosctl` against the nodes — **not** managed by ArgoCD.

## Files

| File | Purpose |
|---|---|
| `controlplane.yaml` | Full Talos machine config for the control plane node |
| `worker.yaml` | Full Talos machine config for worker nodes |
| `cp.yaml` | Minimal control plane bootstrap config used during initial cluster creation |
| `patch-node1.yaml` | Node-specific hostname and network patch for node1 |
| `patch-node2.yaml` | Node-specific hostname and network patch for node2 |
| `patch-worker1.yaml` | Node-specific hostname and network patch for worker1 |
| `patch-storage.yaml` | Enables OpenEBS hostpath requirements at OS level |
| `r730-storage-patch.yaml` | Dell R730 (`talos-u0c-uk3`): three SAS 3TB disks as `UserVolumeConfig` `longhorn-data` / `longhorn-data2` / `longhorn-data3` (+ two NVMe `longhorn-fast` / `longhorn-fast2`), pinned by WWID (one volume per config = one disk) |
| `patch-local-docker-registry.yaml` | Configures Talos container runtime to trust `registry.homelab` without public TLS verification |
| `talosconfig` | `talosctl` client config — contains cluster endpoint and client certificates |

## Applying Changes

```bash
# Apply config to a specific node
talosctl apply-config --nodes <NODE_IP> --file controlplane.yaml

# Apply a patch
talosctl patch mc --nodes <NODE_IP> --patch @patch-node1.yaml

# Upgrade Talos on a node
talosctl upgrade --nodes <NODE_IP> --image ghcr.io/siderolabs/installer:<VERSION>
```

## Longhorn (replacing OpenEBS)

Migrating off OpenEBS hostpath to Longhorn (`bootstrap/longhorn-app.yaml`) -
chosen specifically because it allows a pod on node B to attach a volume whose
data lives on node A (OpenEBS hostpath/LVM-LocalPV are both hard node-pinned).
`numberOfReplicas: 1` cluster-wide - no replication, backup-based durability
instead (not wired up yet, see kanban).

Two real prerequisites, unlike the LVM-LocalPV detour before this (verify
before assuming - that one turned out to need nothing extra, this one
genuinely does, confirmed via Longhorn's own Talos support docs):

1. **`siderolabs/iscsi-tools` + `siderolabs/util-linux-tools` Talos extensions.**
   Longhorn's engine/replica data path is iSCSI - real kernel module
   (`iscsi_tcp`) + host daemon (`iscsid`) dependency, can't be
   container-bundled the way LVM-LocalPV's lvm2 tools were. Both
   `controlplane.yaml` and `worker.yaml`'s `machine.install.image` already
   point at the Image Factory installer with both baked in (schematic
   `613e1592b2...2961245`). Apply per node:
   ```bash
   talosctl upgrade --nodes <NODE_IP> --image factory.talos.dev/installer/613e1592b2da41ae5e265e8789429f22e121aab91cb4deb6bc3c0b6262961245:v1.13.8
   ```
   Single control-plane node in this cluster - add `--preserve` on that one,
   and do both workers first. See the "why cluster back up" exchange in
   session history for the full risk rationale.

2. **Mount the extra disk.** Both files' last document is now a
   `UserVolumeConfig` (`name: longhorn-data`, `diskSelector.match: '!system_disk'`
   - generically picks whichever disk isn't the Talos install disk, safe to
   share across nodes with different disk models). Only applies cleanly to a
   disk with **no existing partition table** - the 3 current extra disks are
   fully partitioned already (real NTFS/ext4 filesystems, not empty) and must
   be wiped first. Wipe is being done manually, outside this repo. Once wiped:
   ```bash
   talosctl apply-config --nodes <NODE_IP> --file worker.yaml   # or controlplane.yaml
   talosctl get volumeconfig --nodes <NODE_IP>                  # confirm provisioned
   ```
   This is a live volume-config change, not an OS install - no reboot, no
   `--preserve` concern, safe to apply independently of step 1's upgrade.

Longhorn auto-registers each node's default disk path (`/var/lib/longhorn`,
on the same EPHEMERAL partition OpenEBS hostpath already used) on install -
that alone gives every node baseline capacity with zero extra config. The
wiped disk becomes a *second* registered disk on the same node once mounted -
same StorageClass, no new one needed, capacity just grows.

## Security Warning

`talosconfig`, `controlplane.yaml`, and `worker.yaml` contain TLS certificates and machine secrets generated during cluster bootstrapping.

**These files must never be committed to a public repository.**

Recommended approaches for secure storage:
- Encrypt with [SOPS + age](https://github.com/getsops/sops) before committing
- Store in a secrets manager (Vault, 1Password, Bitwarden) and reference from CI/CD
- At minimum, keep the repository private
