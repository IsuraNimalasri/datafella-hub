# Case 04 — Non-Root MinIO `Permission denied` + StatefulSet `OrderedReady` Rollout Deadlock

```mermaid
flowchart LR
    S["Symptom: deploy-langfuse timed out\nWaiting for statefulset/minio"] --> D1["1. kubectl logs minio-0\nmkdir /data/langfuse: Permission denied\n(Chainguard UID 65532 vs root:root /data)"]
    D1 --> D2["2. After fixing YAML, pod STILL crashed!\ncurrentRevision != updateRevision\nStatefulSet OrderedReady deadlock"]
    D2 --> F["3. Permanent Fix\ninitContainer chown 65532 + fsGroup 65532\n+ CI auto-deletes deadlocked sts-0"]
```

## 1. Diagnostic Commands (How We Caught BOTH Bugs)
```bash
# 1. Notice minio-0 AGE never reset even after updating the StatefulSet!
kubectl -n langfuse get pods -o wide

# 2. Read the container error
kubectl -n langfuse logs minio-0
# -> mkdir: cannot create directory '/data/langfuse': Permission denied

# 3. Prove the StatefulSet Rollout Deadlock
kubectl -n langfuse get sts minio \
  -o jsonpath='current={.status.currentRevision} update={.status.updateRevision} ready={.status.readyReplicas}{"\n"}'
# -> current=minio-OLD  update=minio-NEW  ready=0

kubectl -n langfuse get pod minio-0 \
  -o jsonpath='securityContext={.spec.securityContext} rev={.metadata.labels.controller-revision-hash}{"\n"}'
# -> securityContext={} rev=minio-OLD  (NEVER received the new fix!)
```

## 2. Root Cause (Two Compounding Issues)
1. **Linux UID vs PVC Ownership (NOT Kubernetes RBAC!):** `cgr.dev/chainguard/minio` runs as hardened non-root UID `65532`, while a fresh `ext4` PVC mounts `/data` as `root:root 0755`.
2. **StatefulSet `OrderedReady` Deadlock:** A Kubernetes `StatefulSet` refuses to roll out `updateRevision` while an existing pod is `CrashLoopBackOff` — waiting forever for it to turn `Ready` before updating it!

## 3. Permanent Fix
- **Manifest:** Add `pod.spec.securityContext.fsGroup: 65532` AND an `initContainer` (`runAsUser: 0`) running `mkdir -p /data/langfuse && chown -R 65532:65532 /data`.
- **CI/CD Automation:** Before `kubectl rollout status statefulset/<name>`, detect `currentRevision != updateRevision && readyReplicas == 0` and delete the stuck `<sts>-0` pod so the StatefulSet immediately recreates it on `updateRevision`.

## 4. Verification
```bash
kubectl -n langfuse get pods -o wide   # All 6 pods 1/1 Running
```
