# Case 03 — Longhorn on Ubuntu 24.04 (`multipathd`) & PostgreSQL `ext4` `lost+found`

```mermaid
flowchart LR
    P1["Trap 1: Ubuntu 24.04 multipathd\nlocks Longhorn iSCSI block devices"] --> F1["Fix: Blacklist ^sd[a-z0-9]+ in /etc/multipath.conf\n+ install open-iscsi & nfs-common"]
    P2["Trap 2: Postgres initdb fails on\nfresh Longhorn ext4 mount (lost+found)"] --> F2["Fix: Set PGDATA=/var/lib/postgresql/data/pgdata\n+ defaultReplicaCount=2 on 2-worker lab"]
```

## 1. Problems Prevented / Solved
1. **`MountVolume.SetUp failed` on Ubuntu 24.04:** Ubuntu Server ships `multipathd`, which claims block devices exposed by Longhorn's iSCSI CSI plugin.
2. **Longhorn Volumes Stuck `Degraded` on 2 Workers:** Default `defaultReplicaCount: 3` cannot place 3 replicas when the control plane is tainted `NoSchedule` and only 2 workers exist.
3. **PostgreSQL `initdb: directory exists but is not empty`:** Fresh `ext4` PersistentVolumes contain a root `lost+found` folder that causes Postgres `initdb` to abort.

## 2. Diagnostic Commands
```bash
# Check worker iSCSI & multipathd status
systemctl is-active iscsid multipathd

# Verify Longhorn StorageClass & worker readiness
kubectl get sc
kubectl -n longhorn-system get nodes.longhorn.io
```

## 3. Permanent Fixes
- **OS Layer (Ansible):** Install `open-iscsi`, `nfs-common`, `cryptsetup`; enable `iscsid`; add `/etc/multipath.conf`:
  ```text
  blacklist {
      devnode "^sd[a-z0-9]+"
  }
  ```
- **Helm Layer:** Set `--set defaultSettings.defaultReplicaCount=2`, `--set persistence.defaultClassReplicaCount=2`, and `--set defaultSettings.storageReservedPercentageForDefaultDisk=30`.
- **PostgreSQL StatefulSet:** Always set `PGDATA: "/var/lib/postgresql/data/pgdata"` instead of mounting directly at `/var/lib/postgresql/data`.
