# Self-Hosted MLOps, LLMOps & Local AI Stack

Running real AI observability and experiment-tracking workloads alongside CKA practice keeps the cluster practical while staying comfortably inside a 2-worker home-lab memory budget.

```mermaid
flowchart LR
    AI["Apple Silicon AI Node\nOllama (Metal GPU)\nLocal LLM Inference"] -. "Traces & Evals" .-> LF["Langfuse OSS (v4)\nWeb + Worker\nCalico NetPol Isolated"]
    AI -. "Experiments & Models" .-> MLF["MLflow OSS (v3)\nTracking Server\n--serve-artifacts"]

    LF --> LF_DB["Longhorn 2-Replica PVCs (12Gi)\nPostgres 17 · ClickHouse (Single-Node)\nRedis 7 · MinIO S3"]
    MLF --> MLF_DB["Longhorn 2-Replica PVCs (15Gi)\nPostgres 17 (5Gi) · Artifacts (10Gi)"]
```

---

## 1. Langfuse OSS (`v4.x` — LLM Engineering & Tracing)
- **Why Custom Kustomize Over Heavy Operators:** Upstream enterprise charts deploy `cert-manager`, `clickhouse-operator`, and ZooKeeper/Keeper clusters requiring 5+ GiB RAM and `100Gi` default ClickHouse disks. For a home lab, running ClickHouse in single-node mode (`CLICKHOUSE_CLUSTER_ENABLED=false`) via clean Kustomize manifests keeps the entire stack lean (`~1.5 GiB` RAM requests, `12Gi` total Longhorn storage).
- **Storage & Security:**
  - 4 Longhorn-backed `StatefulSet`s: PostgreSQL 17 (`3Gi`), ClickHouse (`5Gi`), Redis 7 (`1Gi`), MinIO S3 (`3Gi`).
  - Calico `NetworkPolicy` (`allow-runtime-to-data-only`) restricts database ports strictly to `langfuse-web` & `langfuse-worker`.
  - All 8 runtime secrets are generated inside Vault and synced to Kubernetes in memory via CI (`no_log: true`).
- **Upgrades:** Single-place version pin in `kustomization.yaml` + GitHub Actions `deploy-langfuse` (`deploy-or-upgrade` / `rollback`).

---

## 2. MLflow OSS (`v3.x` — Experiment Tracking & Model Registry)
- **Zero-S3-Friction Artifact Store:** Uses `--serve-artifacts` backed by a `10Gi` expandable Longhorn PVC so client notebooks and scripts only set `MLFLOW_TRACKING_URI` over HTTPS — no S3 keys required on client machines.
- **Home-Lab Tuning & Security:**
  - PostgreSQL 17 `StatefulSet` (`5Gi` Longhorn PVC) isolated behind Calico `NetworkPolicy` (TCP `5432` from `mlflow-server` only).
  - Official `ghcr.io/mlflow/mlflow` image stays untouched (no private Docker registry needed) by installing `psycopg2-binary` via an `initContainer` into a shared `emptyDir` (`PYTHONPATH`).
  - Configured with `--workers 1`, `MLFLOW_SERVER_ENABLE_JOB_EXECUTION=false` (prevents Huey worker OOM spikes), `strategy: Recreate` (prevents RWO PVC multi-attach deadlocks on upgrade), and explicit `--allowed-hosts` + probe `Host: localhost` headers for MLflow v3.5+ reverse-proxy protection.

---

## 3. Dedicated Apple Silicon AI Node (`ainode`)
- Runs **Ollama** natively on macOS (Apple M2, 10-Core Metal GPU, 16 GB unified memory) rather than inside a Linux VM so local LLMs retain full Metal GPU acceleration.
- Can be exposed into Kubernetes cleanly via a selectorless `Service` + manual `EndpointSlice` when cluster workloads need local inference.
