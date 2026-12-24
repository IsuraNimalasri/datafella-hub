# Home Lab Infrastructure (`home-lab-infra`)

Documentation and architecture blueprint for my **`viberanium`** 3-node Proxmox home lab — built to practice production **Kubernetes (CKA / CKS)**, **Zero-Trust Security**, **GitOps CI/CD**, and self-hosted **MLOps / LLMOps**.

```mermaid
flowchart TB
    subgraph Access["Private Access & Cloud Control Layer (Zero Public Lab Ports)"]
        ADMIN["Admin Workstation\nCloudflare WARP + Key-Only SSH"]
        GH["GitHub Actions\nOIDC Identity Provider"]
        S3["Cloud Object Storage\nEncrypted Remote Terraform State"]
        CF["Cloudflare DNS\nPrivate Wildcard Record + DNS-01 TLS"]
    end

    subgraph Platform["Outside-Kubernetes Platform CTs (Unprivileged LXC)"]
        TUN["cloudflared Tunnel\nPrivate WARP Subnet Router"]
        PROXY["Caddy Reverse Proxy (:443)\nWildcard Let's Encrypt via DNS-01"]
        VAULT["HashiCorp Vault (TLS + Raft)\nKV v2 + GitHub OIDC JWT"]
        RUNNER["Self-Hosted GitHub Runner\nTerraform · Ansible · CLI Tools"]
    end

    subgraph Cluster["3-Node Proxmox VE Cluster -> kubeadm Kubernetes v1.35"]
        CP["Control Plane Node\netcd · apiserver · scheduler · cm"]
        W1["Worker Node 1\nLonghorn Replica 1 · Headlamp · Metrics"]
        W2["Worker Node 2\nLonghorn Replica 2 · HA Workloads"]
    end

    subgraph Apps["Self-Hosted AI & MLOps Workloads"]
        LF["Langfuse OSS (v4)\nPostgres · ClickHouse · Redis · MinIO"]
        MLF["MLflow OSS (v3)\nPostgres · Longhorn Artifacts"]
        AI["Apple Silicon AI Node\nOllama + Metal GPU Inference"]
    end

    ADMIN -->|"WARP Private Tunnel"| TUN --> PROXY
    CF -. "DNS-01 Challenge" .-> PROXY
    PROXY --> VAULT & CP

    GH -->|"Job Dispatch"| RUNNER
    RUNNER -->|"OIDC JWT (5m TTL)"| VAULT
    RUNNER -->|"Remote State"| S3
    RUNNER -->|"Terraform / Ansible"| CP

    CP <-->|"Calico BGP (VXLAN MTU Tuned)"| W1 & W2
    W1 <-->|"Longhorn 2-Replica Sync"| W2
    W1 & W2 --> LF & MLF
    AI -. "LLM Traces & Experiments" .-> LF & MLF
```

---

## Documentation Index

| Page | What You'll Find |
|---|---|
| [architecture.md](architecture.md) | 3-node Proxmox topology, VXLAN overlay network, outside-K8s platform CTs, and `kubeadm` Kubernetes stack |
| [ci-cd-and-security.md](ci-cd-and-security.md) | Vault OIDC short-lived auth, Terraform/Ansible pipelines, least-privilege RBAC, Calico NetPols, and native Delete Locks |
| [mlops-and-apps.md](mlops-and-apps.md) | Home-lab-tuned Langfuse OSS (v4), MLflow OSS (v3), Longhorn 2-replica PVCs, and local Ollama AI node |
| [lessons-learned.md](lessons-learned.md) | High-level architectural takeaways & operational patterns |
| [troubleshooting/](troubleshooting/README.md) | **7 real-world CLI incident postmortems** (VXLAN MTU, Terraform timeout, Longhorn `multipathd`/`PGDATA`, MinIO non-root & StatefulSet deadlock, Caddy `--envfile`, MLflow v3 OOM & `403`, K8s event TTL) |
| [learning/](learning/README.md) | **CKA → CKS Learning Hub**: 11-module Zero-to-Hero command playbook, `ValidatingAdmissionPolicy` delete locks, and 5-gate Helm security checklist |
| [architecture.html](architecture.html) | Self-contained interactive animated HTML architecture diagram (download & open in any browser) |

---

## Technology Stack At a Glance

| Layer | Technology |
|---|---|
| **Hypervisor** | 3-Node Proxmox VE (`wakanda`, `okoye`, `wkabi`) + thin `local-lvm` storage |
| **Private Access & TLS** | Cloudflare WARP + `cloudflared` + Caddy (Cloudflare DNS-01 wildcard Let's Encrypt) |
| **Secrets & Identity** | HashiCorp Vault (TLS + Raft, KV v2, OIDC JWT roles) |
| **IaC & Automation** | Terraform (`bpg/proxmox`, encrypted S3 state), Ansible, Kustomize, GitHub Actions self-hosted runner |
| **Kubernetes** | 3-Node `kubeadm` v1.35 on Ubuntu 24.04 (`containerd`, `SystemdCgroup=true`) |
| **Networking & Policy** | Proxmox SDN VXLAN + Calico BGP (`NetworkPolicy`), Gateway API CRDs, CoreDNS |
| **Storage & UI** | Longhorn (default `StorageClass`, 2 replicas, online expansion) + Kubernetes SIG Headlamp UI |
| **MLOps / LLMOps & AI** | Langfuse OSS (`v4`), MLflow OSS (`v3` + PostgreSQL 17), Apple M2 Ollama (`Metal` GPU) |
