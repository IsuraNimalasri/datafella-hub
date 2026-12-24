# datafella-hub

Home Lab engineering hub documenting my **Proxmox + Kubernetes + MLOps / LLMOps home lab architecture**, zero-secret CI/CD patterns, and hands-on **CKA / CKS** infrastructure learnings.

> **Public-Safety Note:** All network addresses, host endpoints, and credentials in this repository are intentionally abstracted. Zero public IPs, internal host IPs, or secrets are stored here.

```mermaid
flowchart TB
    HUB["datafella-hub (Public Knowledge & Architecture Hub)"]
    HUB --> INFRA["docs/home-lab-infra/\nPublic Architecture & Learnings"]
    HUB --> SUB["infra/ (Private Git Submodule)\nLive IaC, Ansible, K8s & CI/CD\n(Authorized Access Only)"]
    INFRA --> A1["architecture.md\n3-Node Proxmox + K8s v1.35 + Overlay"]
    INFRA --> A2["ci-cd-and-security.md\nVault OIDC + Terraform + Ansible + NetPol"]
    INFRA --> A3["mlops-and-apps.md\nLangfuse OSS + MLflow + Ollama AI"]
    INFRA --> A4["lessons-learned.md\nHigh-Level Engineering Takeaways"]
    INFRA --> A5["troubleshooting/\n7 CLI Incident Postmortems"]
    INFRA --> A6["learning/\nCKA/CKS Playbook & Helm Audit"]
    INFRA --> A7["architecture.html\nInteractive Animated Architecture Map"]
```

---

## Modules

| Module | Path | Focus |
|---|---|---|
| **Home Lab Docs (Public)** | [docs/home-lab-infra/](docs/home-lab-infra/README.md) | Public-safe architecture, zero-secret CI/CD patterns, MLOps stack (Langfuse + MLflow + Ollama), lessons learned & animated HTML map |
| **Troubleshooting Postmortems (Public)** | [docs/home-lab-infra/troubleshooting/](docs/home-lab-infra/troubleshooting/README.md) | 7 real-world CLI-first case studies: VXLAN MTU blackhole, Terraform guest-agent timeout, Longhorn `multipathd`/`PGDATA`, non-root MinIO StatefulSet deadlock, Caddy `--envfile`, MLflow v3 Huey OOM & `403`, K8s event TTL |
| **CKA / CKS Learning Hub (Public)** | [docs/home-lab-infra/learning/](docs/home-lab-infra/learning/README.md) | Official CNCF CKA blueprint, 11-module Zero-to-Hero command playbook (incl. native `ValidatingAdmissionPolicy` delete locks), and 5-gate Helm chart security checklist |
| **Home Lab IaC (Private Submodule)** | `infra/` | Private Git submodule linking the live Terraform, Ansible, Kustomize & GitHub Actions codebase *(authorized maintainers only — public clones skip gracefully)* |

---

## Core Design Principles
- **Zero Public Lab Ports:** All private admin UIs sit behind Cloudflare Zero Trust WARP + Caddy DNS-01 wildcard Let's Encrypt HTTPS.
- **Vault Outside Kubernetes:** Secrets management (HashiCorp Vault with TLS + Raft) runs independently of the cluster it protects.
- **Zero Static Secrets in Git or CI:** GitHub Actions self-hosted runner authenticates to Vault via short-lived OIDC JWT tokens (`5m` TTL, IP-bound) and shreds ephemeral keys immediately.
- **Reproducible IaC & GitOps:** Terraform provisions VMs with remote encrypted S3 state; Ansible + Kustomize manage cluster bootstrapping and 1-click app version bumps with rollback.
