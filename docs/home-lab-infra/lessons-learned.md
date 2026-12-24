# Engineering Lessons Learned (Proxmox, Kubernetes & MLOps)

Real failure modes encountered and solved while building this home lab — documented as concise engineering notes for future rebuilds and CKA/CKS preparation.

---

## 1. VXLAN Overlay MTU `1450` PMTU Blackhole
- **Symptom:** Small SSH commands worked across the overlay, but `apt-get` and TLS image pulls hung indefinitely.
- **Diagnosis:** `ping -M do -s 1422` succeeded while `ping -M do -s 1472` dropped 100% of packets — Ubuntu guests defaulted to `MTU 1500` inside an `MTU 1450` VXLAN bridge.
- **Fix:** Set guest NIC `MTU 1450` persistently (Proxmox NIC + Netplan), configure Calico `veth_mtu: "1400"`, and enable `Acquire::ForceIPv4 "true";` for APT on IPv4-only overlays.

---

## 2. Terraform `bpg/proxmox` 15-Minute Apply Timeout
- **Symptom:** VMs cloned and booted in seconds, yet `terraform apply` timed out after 15 minutes waiting for an IP.
- **Root Cause:** Cloud-Init templates did not run `qemu-guest-agent`, so the provider polled forever.
- **Fix:** Set `agent { enabled = false }` when using deterministic static Cloud-Init IPs — apply time dropped from 15m timeout to ~45 seconds.

---

## 3. Longhorn on Ubuntu 24.04 & PostgreSQL `lost+found`
- **Multipath Lock:** Ubuntu 24.04's `multipathd` can claim Longhorn iSCSI devices and cause `MountVolume.SetUp failed`. Blacklist `devnode "^sd[a-z0-9]+"` in `/etc/multipath.conf`.
- **2-Worker Replica Count:** Default Longhorn replica count (`3`) stays permanently degraded on a 2-worker cluster where the control plane is tainted `NoSchedule`. Set `defaultReplicaCount=2`.
- **Postgres `initdb` Failure on `ext4`:** Fresh `ext4` PVCs contain a `lost+found` directory; always set `PGDATA=/var/lib/postgresql/data/pgdata` so Postgres initializes cleanly in a subdirectory.

---

## 4. Non-Root Containers (`fsGroup`) & StatefulSet `OrderedReady` Deadlock
- **Symptom:** Hardened Chainguard MinIO (UID `65532`) failed with `mkdir: Permission denied` on a `root:root` PVC mount; even after fixing the `StatefulSet`, `minio-0` stayed stuck on the old broken revision (`currentRevision != updateRevision`).
- **Why:** Kubernetes `StatefulSet` (`OrderedReady`) refuses to roll out `updateRevision` while an existing pod is `CrashLoopBackOff` — waiting forever for it to turn `Ready`.
- **Fix:** Add `fsGroup: 65532` + an `initContainer` to prepare directory ownership, and automatically delete stuck `<sts>-0` pods in CI whenever `currentRevision != updateRevision && readyReplicas == 0`.

---

## 5. Caddy CLI Validation vs Systemd `EnvironmentFile`
- **Symptom:** Running `caddy validate --config /etc/caddy/Caddyfile && systemctl restart caddy` over SSH failed with `API token '' appears invalid` and skipped the restart.
- **Why:** `systemd` automatically loads `EnvironmentFile=/etc/caddy/cloudflare.env`, whereas an interactive SSH shell does not.
- **Fix:** Always pass `--envfile /etc/caddy/cloudflare.env` to `caddy validate`.

---

## 6. MLflow `v3.x` Memory Spikes & Reverse-Proxy `403`
- **OOMKilled (`Exit Code 137`):** `mlflow server` defaults to `--workers 4` (~1.2 GiB) AND spawns MLflow v3 Huey background job workers right after startup, exceeding `1.5 GiB` RAM. Setting `--workers 1` and `MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false` drops steady RAM to ~350 MiB while keeping Tracking, Registry, Artifacts, and Tracing 100% functional.
- **Reverse-Proxy `403 Invalid Host header`:** MLflow v3.5+ enforces DNS rebinding protection. Configure `--allowed-hosts` for the reverse-proxy hostname AND add `httpHeaders: [{name: Host, value: localhost}]` to Kubernetes HTTP probes (which otherwise send the Pod IP as `Host`).
- **RWO PVC Upgrades:** Single-replica Deployments mounting a `ReadWriteOnce` PVC should use `strategy: type: Recreate` so new pods don't deadlock waiting for the old pod to release the disk.
