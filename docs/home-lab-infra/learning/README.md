# CKA → CKS Learning Hub (`home-lab-infra`)

Structured, hands-on Kubernetes learning roadmap built on top of a real 3-node `kubeadm` cluster (`v1.35`) — aligning directly with the official **CNCF Certified Kubernetes Administrator (CKA)** syllabus and extending into **CKS (Security Specialist)** hardening patterns.

```mermaid
flowchart LR
    S0["Phase 1: Foundations\nZero-to-Hero 11-Module Playbook\nNamespaces · RBAC · NetPol · Storage"]
    S1["Phase 2: Deep Drills\nHelm Security Audit\nTroubleshooting Case Studies"]
    S2["Phase 3: Timed Mocks\n6 Full-Syllabus Mocks\n(2 Med · 2 Adv · 2 Super-Adv)"]
    S3["Phase 4: CKS Bridge\nValidatingAdmissionPolicy\nVault OIDC · Non-Root Hardening"]

    S0 --> S1 --> S2 --> S3
```

---

## Learning Guides in This Folder

| Guide | What It Covers |
|---|---|
| [cka-zero-to-hero-playbook.md](cka-zero-to-hero-playbook.md) | 11 hands-on modules from `kubectl` contexts & namespaces all the way to `etcd` backup/restore, Gateway API, HPA, and native `ValidatingAdmissionPolicy` namespace delete locks |
| [helm-security-checklist.md](helm-security-checklist.md) | 5-gate supply-chain & cluster-RBAC audit workflow to run before installing any third-party Helm chart |
| [../troubleshooting/README.md](../troubleshooting/README.md) | 7 real-world home-lab incident postmortems (VXLAN MTU, CSI storage, StatefulSet deadlocks, OOMKilled, TLS proxy) |

---

## Official CNCF CKA Exam Domain Blueprint (`v1.3x`)

| Domain | Weight | Core Practical Skills Practiced in This Lab |
|---|---:|---|
| **Troubleshooting** | **30%** | Broken `kubelet`, bad static manifests, `OOMKilled (137)`, `CrashLoopBackOff`, DNS (`CoreDNS`), Calico BGP/NetPol drops, CSI mount permissions |
| **Cluster Architecture, Installation & Configuration** | **25%** | `kubeadm` bootstrap & upgrades, `etcdctl` snapshot/restore, RBAC (`Role`/`ClusterRole` + `kubectl auth can-i`), Helm & Kustomize, CRDs |
| **Services & Networking** | **20%** | `ClusterIP` / `NodePort`, CoreDNS resolution, `NetworkPolicy` (default-deny + allowlists), **Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`) |
| **Workloads & Scheduling** | **15%** | Deployments, rolling updates & rollbacks, `ConfigMap`/`Secret`, `ResourceQuota`/`LimitRange`, taints/tolerations, node/pod affinity, HPA |
| **Storage** | **10%** | `StorageClass` (`volumeBindingMode: WaitForFirstConsumer`, `allowVolumeExpansion: true`), `PVC`/`PV`, Longhorn CSI 2-replica sync, `fsGroup` |

---

## Exam Clean-Reset Discipline
To keep practice repeatable without rebuilding the cluster after every mock exam:
1. **Isolate every drill in its own namespace** (e.g., `drill-rbac`, `mock-01-net`).
2. **Automate safe namespace cleanup** with a dry-run-by-default Ansible/GitHub Actions workflow that hard-protects system & platform namespaces (`default`, `kube-system`, `kube-public`, `kube-node-lease`, `calico-system`, `tigera-operator`, `longhorn-system`, `headlamp`, `langfuse`, `mlflow`).
3. **Snapshot clean VM base states** in Proxmox before practicing destructive cluster upgrades or `etcd` disaster-recovery drills.

---

## Curated Community References
- **Linux Foundation Official CKA Curriculum:** https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- **Benjamin Muschko (`bmuschko`) CKA / CKAD / CKS Practice Repositories:** https://github.com/bmuschko?tab=repositories
- **The Platform Lab CKA Study Roadmap:** https://github.com/theplatformlab/CKA-Certified-Kubernetes-Administrator
- **Kubernetes Official Docs (Allowed During Exam):** https://kubernetes.io/docs/home/
