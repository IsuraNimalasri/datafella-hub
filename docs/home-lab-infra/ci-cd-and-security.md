# Zero-Secret CI/CD & Defense-in-Depth Security

## 1. Ephemeral OIDC Secret Delivery (Zero Static Secrets in Git)

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant RUN as Self-Hosted Runner CT
    participant V as HashiCorp Vault CT (TLS+Raft)
    participant K8S as Kubernetes / Proxmox

    GH->>RUN: Dispatch workflow (branch: main)
    RUN->>GH: Request short-lived OIDC JWT
    RUN->>V: Authenticate JWT (role bound to repo + main + runner IP)
    V-->>RUN: Issue 5-minute least-privilege Vault token
    RUN->>V: Read scoped KV v2 secrets into RAM
    RUN->>K8S: Execute Terraform / Ansible / Kustomize (no_log)
    RUN->>RUN: Shred ephemeral SSH key (if: always())
```

### Security Controls Built Into Every Pipeline
- **Vault Outside Kubernetes:** HashiCorp Vault runs in its own unprivileged LXC container (`swap=0`, TLS enabled, Raft storage) so cluster rebuilds or compromises never affect the root of trust.
- **Strict OIDC Claim & CIDR Binding:** Each workflow uses its own least-privilege Vault JWT role (`proxmox-tf-runner`, `cka-ansible-runner`, `cka-token-writer`, `langfuse-deployer`, `mlflow-deployer`) restricted to:
  - Exact GitHub repository & `refs/heads/main`
  - Exact self-hosted runner private IP (`/32`)
  - `5m` token TTL (`15m` max)
- **Zero Secrets in Logs or Disk:** GitHub Actions masks all fetched secrets, Ansible secret-sync tasks use `no_log: true`, and temporary SSH keys are shredded in `if: always()`.
- **Remote Encrypted State:** Terraform state lives in a private, server-side-encrypted S3 bucket with least-privilege S3-only credentials fetched from Vault in memory.

---

## 2. Dedicated Automation Workflows

| Workflow | Purpose | Safety Guardrails |
|---|---|---|
| **Terraform Infra (`proxmox-home-lab-node-infra`)** | Modular `validate` → `plan` → gated `apply` for Proxmox VMs | Scoped Proxmox API role (`privsep=1`), `apply` restricted to explicit `workflow_dispatch` |
| **K8s Bootstrap (`cka-cluster-bootstrap`)** | Staged Ansible (`01` prereqs → `02` control plane → `03` workers → `04` Headlamp → `05` Longhorn) | Idempotent stages, selectable single-node test before full rollout |
| **Short-Lived UI Tokens (`cka-refresh-token`)** | Mints time-bound (`15m–2h`) Kubernetes Bearer tokens directly into Vault KV | Masked output, zero tokens printed to CI logs |
| **Exam Reset Ops (`cka-exam-ops`)** | Lists cluster state, checks health, cleans exam namespaces & cluster objects | `dry_run: true` by default; hard-blocks deletion of `kube-*`, `headlamp`, `longhorn-system`, `langfuse`, `mlflow` |
| **App Lifecycles (`deploy-langfuse`, `deploy-mlflow`)** | Kustomize `validate-dry-run`, `deploy-or-upgrade`, `status`, and 1-click `rollback` | Version pinning in `kustomization.yaml` + optional semver override + StatefulSet deadlock recovery |

---

## 3. Kubernetes Defense-in-Depth Layers

1. **SSH Key-Only Hardening:** Every platform CT and Kubernetes VM enforces `PasswordAuthentication no` and `PermitRootLogin prohibit-password`.
2. **Least-Privilege Service Principals:** Application and database pods use dedicated `ServiceAccount`s with `automountServiceAccountToken: false`; deployment ServiceAccounts are scoped strictly to a single namespace via `Role` + `RoleBinding`.
3. **Calico Zero-Trust `NetworkPolicy`:** Database StatefulSets (`postgres`, `clickhouse`, `redis`, `minio`) reject all ingress except explicitly labeled `tier: runtime` application pods on exact database ports.
4. **Native Namespace Delete Locks (`ValidatingAdmissionPolicy`):** Kubernetes `admissionregistration.k8s.io/v1` CEL admission policies block `DELETE` on namespaces labeled `protect/delete-lock=true` — stopping accidental deletion before `etcd` even for `cluster-admin`.
