# Case Study 06: MLflow v3 `OOMKilled (Exit 137)` & Reverse-Proxy `403 Forbidden`

> **Layer:** MLOps Runtime (`MLflow OSS v3` on Kubernetes behind Caddy HTTPS)
> **Severity:** High — CrashLoopBackOff on startup and silent probe/proxy rejections

```mermaid
flowchart TD
    POD["MLflow v3 Pod Startup"] --> T1["Trap 1: Default --workers 4\n4x Python + Gunicorn/Uvicorn ~1.2GiB+"]
    T1 --> OOM1["OOMKilled (Exit 137) at 1GiB limit"]
    POD --> T2["Trap 2: MLflow v3 Huey Job Workers\nSpawns background worker processes 9s post-boot"]
    T2 --> OOM2["OOMKilled (Exit 137) at 1.5GiB limit"]
    POD --> T3["Trap 3: MLflow v3.5+ --allowed-hosts\nRejects kubelet Pod-IP Host header + Proxy FQDN"]
    T3 --> E403["HTTP 403 Invalid Host header"]

    OOM1 & OOM2 & E403 --> FIX["Production Home-Lab Config:\n1. --workers 1\n2. MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false\n3. memory limit: 2Gi\n4. --allowed-hosts 'localhost,localhost:*,<app-fqdn>'\n5. Probe httpHeaders: Host: localhost"]
```

## 1. Symptoms
1. **First crash:** Pod enters `OOMKilled` (`Exit Code: 137`) seconds after boot with `limits.memory: 1024Mi`.
2. **Second crash (after setting `--workers 1` and bumping to `1536Mi`):** Uvicorn logs `Application startup complete`, then `9 seconds` later the pod dies again with `OOMKilled (Exit Code: 137)`.
3. **Host header traps:** Accessing MLflow via reverse proxy or running kubelet HTTP probes against `/health` returns `403 Forbidden (Invalid Host header)` unless host allowlisting and probe headers are configured explicitly.

## 2. Diagnostic CLI Commands
```bash
# 1. Inspect termination reason and exit code (137 = SIGKILL / cgroup OOM)
kubectl describe pod -n mlflow -l app=mlflow | grep -A8 "Last State:"

# 2. Inspect previous crashed container logs
kubectl logs -n mlflow -l app=mlflow --previous --tail=50

# 3. Watch live memory footprint during startup
kubectl top pod -n mlflow --containers
```

## 3. Root Cause
1. **Default Worker Fan-Out (`--workers 4`):** `mlflow server` defaults to `4` Python web workers, multiplying base import memory (SQLAlchemy, FastAPI/Uvicorn, Pydantic, MLflow SDK) by 4× — immediately breaching a `1GiB` container limit.
2. **MLflow v3 Background Job Workers (Huey):** MLflow v3 enables an asynchronous background job subsystem (`mlflow.server.jobs`) by default for heavy UI-triggered GenAI evaluation/scoring jobs. Roughly 9 seconds after Uvicorn starts, it spawns extra Huey worker subprocesses that push memory past `1536Mi`.
3. **Strict DNS-Rebinding Host Validation (MLflow v3.5+):** MLflow validates the HTTP `Host` header against `--allowed-hosts`. Kubelet's default `httpGet` probe sends `Host: <POD_IP>:5000`, and a reverse proxy sends `Host: <app-fqdn>` — both get rejected with `403` unless explicitly handled.

## 4. Permanent Fix
Combine worker capping, disabling unnecessary Huey workers for home-lab tracking, a `2Gi` memory ceiling, and explicit `Host` headers on probes:

```yaml
args:
  - "server"
  - "--host=<BIND_ALL_INTERFACES>"
  - "--port=5000"
  - "--workers=1"
  - "--backend-store-uri=$(MLFLOW_BACKEND_STORE_URI)"
  - "--default-artifact-root=/mlflow/artifacts"
  - "--serve-artifacts"
  - "--allowed-hosts=localhost,localhost:*,mlflow.lab.example.internal,mlflow.lab.example.internal:*"
env:
  - name: MLFLOW_SERVER_ENABLE_JOB_EXECUTION
    value: "false"
resources:
  requests:
    cpu: 100m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 2Gi
startupProbe:
  httpGet:
    path: /health
    port: 5000
    httpHeaders:
      - name: Host
        value: localhost
  timeoutSeconds: 5
  failureThreshold: 30
```

> **What does `MLFLOW_SERVER_ENABLE_JOB_EXECUTION: "false"` affect?**
> Core experiment tracking (`mlflow.log_params`, `log_metrics`, `log_artifacts`), Model Registry, Prompts, Tracing, and the full UI all work 100% normally. Only async server-side UI background jobs (heavy GenAI batch evals triggered inside the server process) are disabled — saving ~600–900 MiB of idle RAM.

## 5. Verification
```bash
# Verify 0 restarts and steady memory usage
kubectl get pods -n mlflow -o wide
kubectl top pod -n mlflow

# Verify health endpoint end-to-end through HTTPS reverse proxy
curl -fsS https://mlflow.lab.example.internal/health
# Expected: OK
```

## Key Takeaway
In Python MLOps containers (MLflow v3, Airflow, Gunicorn/Uvicorn), **exit code `137` almost always means multi-process worker fan-out**, not a memory leak. Cap `--workers`, disable unused background job daemons on small nodes, and always add `httpHeaders: [{name: Host, value: localhost}]` to probes when DNS-rebinding protection is enabled.
