# Infrastructure & Kubernetes Architecture

## 1. Physical Proxmox Cluster (`viberanium`)

Three commodity laptops/mini-PCs clustered with Proxmox VE and Corosync provide true **multi-host failure-domain isolation** — every Kubernetes node runs on a separate physical host so worker drains, storage replication, and failover drills mirror production.

| Physical Host | Role | Hardware Tier | Storage Pool | Hosted Guests |
|---|---|---|---|---|
| **`wakanda`** | Hypervisor + Overlay Gateway | 8-core Ryzen, 27 GB RAM | Thin `local-lvm` | `cloudflared` CT, Caddy Proxy CT, K8s Control Plane VM |
| **`okoye`** | Hypervisor + Platform Services | 4-core i7, 15 GB RAM | Thin `local-lvm` | HashiCorp Vault CT, GitHub Runner CT, K8s Worker 1 VM |
| **`wkabi`** | Hypervisor + High-Capacity Storage | 4-core i7, 15 GB RAM | Thin `local-lvm` + dedicated SSD | K8s Worker 2 VM, utility CTs |
| **`ainode`** | Dedicated Local AI Inference | Apple M2 (10-Core Metal GPU), 16 GB RAM | Native macOS NVMe | Ollama local LLM serving (stays native macOS to keep Metal GPU speed) |

---

## 2. Network Isolation & Private HTTPS (`Zero Public Lab Ports`)

```mermaid
flowchart LR
    USER["Admin Browser\n(Cloudflare WARP ON)"] -->|"Encrypted WARP Tunnel"| EDGE["cloudflared CT\n(Outbound-Only Tunnel)"]
    EDGE -->|"Private Overlay VXLAN"| CADDY["Caddy Reverse Proxy CT\nWildcard Let's Encrypt HTTPS :443"]
    CADDY --> S1["Vault UI"]
    CADDY --> S2["Headlamp K8s UI"]
    CADDY --> S3["Longhorn Storage UI"]
    CADDY --> S4["Langfuse OSS UI"]
    CADDY --> S5["MLflow Tracking UI"]
    CADDY --> S6["Proxmox VE UI"]
```

- **Dedicated SDN VXLAN Overlay:** All platform CTs and Kubernetes VMs sit on a dedicated Proxmox SDN VXLAN network (`MTU 1450`) isolated from the home LAN, with NAT masquerade on the gateway host.
- **No Port-Forwarding on Home Router:** Inbound access runs exclusively over **Cloudflare WARP** via an outbound-only `cloudflared` container.
- **Real Green-Padlock HTTPS Without Public Exposure:**
  - A DNS-only (unproxied) wildcard record points private lab subdomains to the internal Caddy LXC address.
  - Caddy uses the **Cloudflare DNS-01 ACME challenge** (scoped `Zone:DNS:Edit` token) to auto-renew a trusted Let's Encrypt wildcard certificate without opening port `80` or `443` to the internet.
  - Because Caddy runs as a standalone LXC outside Kubernetes, breaking or rolling back the Kubernetes cluster during CKA/CKS drills never interrupts Vault or Proxmox HTTPS access.

---

## 3. Kubernetes Cluster Design (`kubeadm` v1.35)

Provisioned via **Terraform** from Ubuntu 24.04 Cloud-Init templates and bootstrapped via idempotent **Ansible** playbooks:

| Node | Role | Sizing | Key Components |
|---|---|---|---|
| **Control Plane** (`wakanda`) | Tainted `NoSchedule` | 4 vCPU, 6 GiB RAM, 64 GiB | `etcd`, `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, CoreDNS, Helm v3 |
| **Worker 1** (`okoye`) | General + Storage | 6 vCPU, 8 GiB RAM, 64 GiB | `containerd`, Calico BGP, Longhorn Replica 1, Headlamp UI, `metrics-server` |
| **Worker 2** (`wkabi`) | General + Storage | 4 vCPU, 6 GiB RAM, 64 GiB | `containerd`, Calico BGP, Longhorn Replica 2, HA application workloads |

### Key Cluster Choices
- **Non-Overlapping Pod CIDR:** Calico Pod CIDR is chosen outside both the home LAN and overlay subnets, with `veth_mtu: 1400` inside `MTU 1450` VXLAN to eliminate PMTU fragmentation.
- **Longhorn Distributed Block Storage:** Configured as the cluster's default `StorageClass` with `defaultReplicaCount: 2` (matching 2 schedulable workers), `allowVolumeExpansion: true`, and `30%` OS disk reservation so workloads can never fill root disks.
- **CKA / CKS Exam Fidelity:** Built with native `kubeadm` (not a black-box wrapper), Gateway API CRDs installed, `metrics-server` active for HPA v2, native `ValidatingAdmissionPolicy` enabled, and clean Proxmox VM snapshots (`cka-clean-base`) enabling 45-second bare-metal cluster resets after break/fix chaos drills.
