# 5-Gate Helm Chart Security Audit Checklist

Installing a third-party Helm chart directly with `helm install` blindly executes templates that can create `cluster-admin` bindings, `privileged: true` pods, or unpinned `:latest` container images. Run these **5 read-only gates** before deploying any chart into a cluster.

```mermaid
flowchart LR
    G1["Gate 1: Provenance\nOfficial repo + pinned version"] --> G2["Gate 2: Render Offline\nhelm template (no apply)"]
    G2 --> G3["Gate 3: RBAC Blast Radius\nClusterRole & Secrets access"]
    G3 --> G4["Gate 4: Pod Security\nprivileged · hostPath · root"]
    G4 --> G5["Gate 5: Supply Chain\nPinned image tags + NetworkPolicy"]
```

---

## Gate 1: Verify Chart Provenance & Pin Exact Version
- Prefer CNCF / Kubernetes SIG / vendor-official OCI or HTTPS repositories.
- Never omit `--version` in IaC/CI pipelines — an unpinned install silently pulls breaking or compromised upgrades.

```bash
helm search repo <repo>/<chart> --versions | head -n 10
```

## Gate 2: Render Manifests Locally Before Touching the Cluster
Never pipe straight into the cluster without inspecting the rendered YAML:

```bash
helm template release-audit <repo>/<chart> \
  --version <PINNED_VERSION> \
  --namespace <TARGET_NS> \
  -f values.yaml > /tmp/rendered-chart.yaml
```

## Gate 3: Inspect Cluster-Wide RBAC Blast Radius
Check every `ClusterRole` and `ClusterRoleBinding` the chart creates. Flag wildcard verbs (`"*"`), `secrets` read access across all namespaces, or `pods/exec`:

```bash
grep -n -A25 "kind: ClusterRole" /tmp/rendered-chart.yaml
grep -n -E 'verbs:.*"\*"|resources:.*"secrets"|pods/exec' /tmp/rendered-chart.yaml
```

## Gate 4: Audit Pod Security Contexts & Host Escape Vectors
Understand *why* a chart requests elevated privileges:
- **Legitimate host-level CSI/CNI drivers** (e.g., Longhorn, Calico) genuinely require `privileged: true`, `hostPID`, and `hostPath` to manage block devices or kernel networking.
- **Regular web UIs & stateless apps** (e.g., Headlamp, dashboards, MLOps apps) should **never** run as root, mount `hostPath`, or set `privileged: true`.

```bash
grep -n -E "privileged: true|hostNetwork: true|hostPID: true|hostPath:|runAsUser: 0|allowPrivilegeEscalation: true" /tmp/rendered-chart.yaml
```

## Gate 5: Verify Image Pinning & Network Exposure
Check every image tag (no floating `:latest` tags in production) and confirm whether the chart exposes services via `LoadBalancer`/`NodePort` or ships with a `NetworkPolicy`:

```bash
grep -n "image:" /tmp/rendered-chart.yaml
grep -n -E "type: (NodePort|LoadBalancer)|kind: NetworkPolicy" /tmp/rendered-chart.yaml
```

---

## Real-World Comparison From This Lab

| Chart | Expected Security Profile | Audit Verdict |
|---|---|---|
| **Kubernetes SIG Headlamp** | Stateless UI, non-root, read-only root FS, no `ClusterRole` escalation beyond user's bearer token | Low blast radius; keep behind private proxy + short-lived tokens |
| **Longhorn CSI** | Distributed block storage engine — requires `privileged: true`, `hostPath`, and cluster-wide PV/PVC RBAC | High privilege by design; restrict UI strictly behind private WARP HTTPS and pin chart versions |
