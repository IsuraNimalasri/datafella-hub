# Case Study 07: Reading Kubernetes `Unhealthy` Boot Events vs. Actual Cluster Health

> **Layer:** Kubernetes Observability & CKA Triage (`Headlamp` / `kubectl get events`)
> **Severity:** Low (False Alarm) — High signal-to-noise lesson for exam & production incident triage

```mermaid
flowchart LR
    UI["Dashboard Events View:\nOrange 'Unhealthy' & 'FailedCreatePodSandbox'"] --> Q{"Check Count & Last Seen\n+ Current Pod READY State"}
    Q -->|"Count: 1-2, Last Seen: 30m ago\nAND Pods: 1/1 Running (0 recent restarts)"| OK["Historical Cold-Boot Noise\n(Auto-expires after 1h Event TTL)"]
    Q -->|"Count Rising, Last Seen: <1m ago\nOR Pods: 0/1 CrashLoopBackOff"| INC["Active Incident -> Investigate\nkubectl describe / logs"]
```

## 1. Symptoms
Shortly after bootstrapping a fresh `kubeadm` cluster or rebooting worker nodes, opening the Kubernetes Dashboard (**Headlamp → Events**) shows alarming orange badges:
- `calico-node-*` → `Unhealthy`: `Readiness probe failed: BIRD is not ready: dial unix /var/run/calico/bird.ctl: connection refused`
- `metrics-server-*` → `FailedCreatePodSandbox`: `plugin type="calico" failed: stat /var/lib/calico/nodename: no such file or directory`
- `metrics-server-*` → `Unhealthy`: `HTTP probe failed with statuscode: 500`

## 2. Diagnostic CLI Commands
Always cross-check historical **Events** against **live pod & node state**:

```bash
# 1. Check live pod readiness and restart counts across all namespaces
kubectl get pods -A

# 2. Check node conditions (Ready=True, zero Memory/Disk/PID pressure)
kubectl get nodes -o wide

# 3. Inspect events sorted strictly by last timestamp (newest at bottom)
kubectl get events -A --sort-by='.lastTimestamp' | tail -n 25

# 4. Verify metrics-server is actively serving real CPU/RAM metrics
kubectl top nodes
```

## 3. Root Cause
This is normal **cold-boot ordering** combined with Kubernetes **Event retention (`--event-ttl=1h`)**:
1. When a freshly joined node boots, `kubelet` schedules `metrics-server` and `calico-node` in parallel.
2. For ~15–30 seconds before `calico-node` finishes initializing `/var/lib/calico/nodename` and starting the `BIRD` BGP daemon socket (`/var/run/calico/bird.ctl`), `kubelet` logs 1–2 transient `FailedCreatePodSandbox` / `Unhealthy` events.
3. Once `calico-node` finishes booting, BGP peering establishes, `metrics-server` starts cleanly, and every pod reaches `1/1 Running`.
4. Because `kube-apiserver` retains `Event` objects for **1 hour** by default, Headlamp displays those 30-minute-old warnings prominently even though the cluster is 100% healthy right now.

## 4. Triage Rule of Thumb (CKA & Production)
Never judge cluster health solely from the **Events** page. Always check three fields in order:

| Field | Transient Boot Noise | Active Production Outage |
|---|---|---|
| **`READY` / `STATUS`** | `1/1 Running` (all core pods) | `0/1`, `CrashLoopBackOff`, `Pending` |
| **`Count`** | `1` or `2` (frozen) | Rapidly incrementing (`15`, `40`, `100+`) |
| **`Last Seen`** | Minutes ago (matches boot/deploy time) | Seconds ago (`5s`, `12s`) |

## 5. Verification
```bash
# Expect 0 non-Running / non-Completed pods
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded

# Wait >1h after boot (or verify newest events show no fresh Warning entries)
kubectl get events -A --field-selector type=Warning --sort-by='.lastTimestamp'
```

## Key Takeaway
In Kubernetes, **Events are a 1-hour rear-view mirror, not a live health gauge**. Pair `kubectl get events --sort-by='.lastTimestamp'` with `kubectl get pods -A` and `kubectl top nodes` before making changes to a healthy cluster.
