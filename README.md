# datafella-hub

Public engineering hub documenting my **Proxmox + Kubernetes + MLOps / LLMOps home lab architecture**, zero-secret CI/CD patterns, and hands-on **CKA / CKS** infrastructure learnings.

> **Public-Safety Note:** All network addresses, host endpoints, and credentials in this repository are intentionally abstracted. Zero public IPs, internal host IPs, or secrets are stored here.

```mermaid
flowchart TB
    HUB["datafella-hub (Public Knowledge & Architecture Hub)"]
    HUB --> INFRA["docs/home-lab-infra/\nHome Lab Infrastructure Module"]
    INFRA --> A1["architecture.md\n3-Node Proxmox + K8s v1.35 + Overlay"]
    INFRA --> A2["ci-cd-and-security.md\nVault OIDC + Terraform + Ansible + NetPol"]
    INFRA --> A3["mlops-and-apps.md\nLangfuse OSS + MLflow + Ollama AI"]
    INFRA --> A4["lessons-learned.md\nReal Debugging & CKA/CKS Notes"]
    INFRA --> A5["architecture.html\nInteractive Animated Architecture Map"]
```

---

## Modules

| Module | Path | Focus |
|---|---|---|
| **Home Lab Infrastructure** | [docs/home-lab-infra/](docs/home-lab-infra/README.md) | 3-node Proxmox VE cluster, outside-K8s Vault + GitHub Runner + Caddy DNS-01 proxy, 3-node `kubeadm` Kubernetes (`v1.35`), Longhorn 2-replica storage, Langfuse OSS, MLflow OSS, and Apple Silicon Ollama AI node |

---

## Core Design Principles
- **Zero Public Lab Ports:** All private admin UIs sit behind Cloudflare Zero Trust WARP + Caddy DNS-01 wildcard Let's Encrypt HTTPS.
- **Vault Outside Kubernetes:** Secrets management (HashiCorp Vault with TLS + Raft) runs independently of the cluster it protects.
- **Zero Static Secrets in Git or CI:** GitHub Actions self-hosted runner authenticates to Vault via short-lived OIDC JWT tokens (`5m` TTL, IP-bound) and shreds ephemeral keys immediately.
- **Reproducible IaC & GitOps:** Terraform provisions VMs with remote encrypted S3 state; Ansible + Kustomize manage cluster bootstrapping and 1-click app version bumps with rollback.
