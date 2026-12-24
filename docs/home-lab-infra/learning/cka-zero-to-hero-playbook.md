# CKA Zero-to-Hero Hands-On Playbook (11 Modules)

A distilled, cluster-agnostic command playbook covering every foundational skill needed before attempting timed **CKA** mock exams — plus a bonus **CKS-grade** module on locking down accidental `kubectl delete ns` mistakes with native Kubernetes `ValidatingAdmissionPolicy`.

```mermaid
flowchart TB
    M1["01-03: Foundation\nContexts · Namespaces · Pods · Deployments"]
    M2["04-06: Data & Traffic\nConfigMaps/Secrets · Services · Gateway API · PVCs"]
    M3["07-09: Control & Ops\nScheduling · RBAC · NetworkPolicies · Logs"]
    M4["10-11: Cluster & Guardrails\netcd Backup/Restore · ValidatingAdmissionPolicy Locks"]
    M1 --> M2 --> M3 --> M4
```

> **Exam Speed Setup (Run Once Per Session):**
> ```bash
> alias k=kubectl
> export do="--dry-run=client -o yaml"
> export now="--force --grace-period=0"
> ```

---

## Module 01: Contexts, Nodes & Fast Navigation
Always confirm **which cluster** and **which namespace** you are targeting before running any mutating command.
```bash
k config get-contexts
k config use-context <CLUSTER_CONTEXT>
k config set-context --current --namespace=<TARGET_NS>
k get nodes -o wide
```

## Module 02: Namespaces & Pod Lifecycle
Never mix lab drills into `default`. Generate clean manifests with `$do` instead of typing YAML from scratch.
```bash
k create ns lab-basics
k run web --image=nginx:1.27-alpine --port=80 -n lab-basics $do > pod.yaml
k apply -f pod.yaml
k get pods -n lab-basics -o wide --show-labels
```

## Module 03: Deployments, Rolling Updates & Rollbacks
```bash
k create deploy app --image=nginx:1.26-alpine --replicas=3 -n lab-basics
k set image deploy/app nginx=nginx:1.27-alpine -n lab-basics
k rollout status deploy/app -n lab-basics
k rollout history deploy/app -n lab-basics
k rollout undo deploy/app -n lab-basics
```

## Module 04: ConfigMaps & Secrets (Without Leaking to Git)
```bash
k create configmap app-cfg --from-literal=APP_MODE=staging -n lab-basics
k create secret generic app-sec --from-literal=API_KEY='<REDACTED>' -n lab-basics
# Mount as envFrom or read-only volume in Pod spec
```

## Module 05: Services, CoreDNS & Gateway API (`HTTPRoute`)
Verify internal DNS from a temporary ephemeral debug pod:
```bash
k expose deploy app --port=80 --target-port=80 -n lab-basics
k run dns-test --rm -it --restart=Never --image=busybox:1.36 -n lab-basics -- \
  nslookup app.lab-basics.svc.cluster.local
```
In modern CKA (`v1.3x+`), **Gateway API** (`GatewayClass` → `Gateway` → `HTTPRoute`) replaces legacy `Ingress` for path/header traffic splitting:
```bash
k get gatewayclass,gateway,httproute -A
```

## Module 06: Storage (`StorageClass`, `PVC`, Online Expansion)
Check the default `StorageClass` and verify `ALLOWVOLUMEEXPANSION: true` before resizing a `PVC`:
```bash
k get sc
# Patch PVC spec.resources.requests.storage (CSI driver resizes online)
k patch pvc data-pvc -n lab-basics \
  -p '{"spec":{"resources":{"requests":{"storage":"4Gi"}}}}'
```

## Module 07: Scheduling (Taints, Tolerations, Node Affinity & HPA)
```bash
# Inspect taints on control plane & workers
k get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# Autoscale a Deployment (requires metrics-server + CPU requests set!)
k autoscale deploy app --min=2 --max=6 --cpu-percent=70 -n lab-basics
k get hpa -n lab-basics
```

## Module 08: Least-Privilege RBAC (`ServiceAccount` + `Role` + `RoleBinding`)
Always verify permissions using `kubectl auth can-i --as=...` rather than guessing:
```bash
k create sa auditor -n lab-basics
k create role pod-reader --verb=get,list,watch --resource=pods -n lab-basics
k create rolebinding auditor-read --role=pod-reader --serviceaccount=lab-basics:auditor -n lab-basics

k auth can-i list pods -n lab-basics --as=system:serviceaccount:lab-basics:auditor     # yes
k auth can-i delete pods -n lab-basics --as=system:serviceaccount:lab-basics:auditor   # no
```

## Module 09: Zero-Trust `NetworkPolicy` (Default-Deny + Explicit Allow)
Start every sensitive namespace with a **default-deny ingress** policy, then open only the exact pod label + port pairs required (plus UDP/TCP `53` for CoreDNS when restricting egress):
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: lab-basics
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

## Module 10: `etcd` Snapshot Backup & Restore (Control Plane Drill)
Inspect the live `/etc/kubernetes/manifests/etcd.yaml` to get the exact `--cert-file`, `--key-file`, and `--trusted-ca-file` paths — never memorize hardcoded paths blindly:
```bash
ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://localhost:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/etcd-backup.db
```

## Module 11 (Bonus CKS Guardrail): Preventing Accidental `kubectl delete ns`
Even with RBAC, a `cluster-admin` can still wipe a production namespace with one typo (`k delete ns billing`). Kubernetes `v1.30+` includes GA **`ValidatingAdmissionPolicy`** (zero external webhook needed!) to block deletion of any namespace carrying `protected: "true"`:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: protect-critical-namespaces
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["DELETE"]
        resources: ["namespaces"]
  validations:
    - expression: "!(has(oldObject.metadata.labels) && oldObject.metadata.labels['protected'] == 'true')"
      message: "Namespace has label protected=true. Remove the lock label intentionally before deleting."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: protect-critical-namespaces-binding
spec:
  policyName: protect-critical-namespaces
  validationActions: ["Deny"]
```

To intentionally delete a locked namespace, an admin must perform an explicit two-step unlock:
```bash
k label ns billing protected-
k delete ns billing
```
