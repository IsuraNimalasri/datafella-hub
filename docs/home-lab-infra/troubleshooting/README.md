# Real-World Troubleshooting Case Studies (`home-lab-infra`)

Command-line-first engineering postmortems from building and operating a 3-node Proxmox + `kubeadm` Kubernetes + Vault + Longhorn + Langfuse + MLflow home lab. Every note follows the same pattern: **Symptom → Diagnostic CLI → Root Cause → Permanent Fix → Verification**.

```mermaid
flowchart TD
    START["Incident / Outage"] --> L1{"Layer 1: Infrastructure / Network\nVXLAN MTU · Terraform · Proxmox?"}
    L1 -- "Yes" --> C1["01: VXLAN MTU Blackhole\n02: Terraform Guest-Agent Timeout"]
    L1 -- "No" --> L2{"Layer 2: Storage & StatefulSets\nLonghorn · Postgres · Non-Root?"}
    L2 -- "Yes" --> C2["03: Longhorn multipathd & PGDATA\n04: MinIO UID 65532 + STS Deadlock"]
    L2 -- "No" --> L3{"Layer 3: Proxy & App Runtime\nCaddy TLS · OOMKilled · Probes?"}
    L3 -- "Yes" --> C3["05: Caddy --envfile & 404\n06: MLflow v3 Huey OOM & 403 Host"]
    L3 -- "No" --> C4["07: K8s Event TTL vs Live Health"]
```

## Case Study Index

| # | Incident / Problem Solved | Layer | Key Takeaway |
|---:|---|---|---|
| **01** | [VXLAN MTU 1450 PMTU Blackhole](01-vxlan-mtu-pmtu-blackhole.md) | SDN / Networking | Match guest NIC MTU (`1450`) & Calico `veth_mtu` (`1400`) to VXLAN overhead |
| **02** | [Terraform `bpg/proxmox` 15-Min Timeout](02-terraform-proxmox-agent-timeout.md) | IaC / Proxmox | Set `agent { enabled = false }` when Cloud-Init templates lack `qemu-guest-agent` |
| **03** | [Longhorn `multipathd` & Postgres `lost+found`](03-longhorn-ubuntu24-multipathd-and-pgdata.md) | CSI Storage | Blacklist `sd*` in `/etc/multipath.conf` + always set `PGDATA` to a subdirectory |
| **04** | [Non-Root MinIO `Permission denied` & StatefulSet Deadlock](04-nonroot-minio-fsgroup-and-statefulset-deadlock.md) | Security / K8s | Add `fsGroup: 65532` + `initContainer chown`; delete deadlocked `<sts>-0` when `currentRevision != updateRevision` |
| **05** | [Caddy `404` & `validate` Missing `EnvironmentFile`](05-caddy-dns01-envfile-and-404.md) | Reverse Proxy / TLS | Pass `--envfile` when running `caddy validate` from an interactive SSH shell |
| **06** | [MLflow v3 `OOMKilled (137)` & Proxy `403 Host`](06-mlflow-v3-oomkilled-huey-and-proxy-403.md) | MLOps Runtime | Set `--workers 1`, `MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false`, `--allowed-hosts` & probe `Host: localhost` |
| **07** | [Old `Unhealthy` Boot Events vs Live Pod Health](07-k8s-boot-events-vs-live-health.md) | Observability / CKA | Always inspect `Count` & `Last Seen` — K8s retains `Event` history for `1h` after recovery |
