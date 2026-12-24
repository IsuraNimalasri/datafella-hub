# Case Study 05: Caddy `404` & `caddy validate` Failing on Missing `EnvironmentFile`

> **Layer:** Private Reverse Proxy / Wildcard TLS (`Caddy` + Cloudflare DNS-01)
> **Severity:** Medium — New services unreachable over HTTPS even though Kubernetes pods are healthy

```mermaid
flowchart LR
    DEV["Admin SSH Session\n(No CF_API_TOKEN in shell env)"]
    DEV -->|"caddy validate --config /etc/caddy/Caddyfile"| FAIL["ERROR: API token '' appears invalid\n(Caddyfile uses {env.CF_API_TOKEN})"]
    DEV -->|"caddy validate --config ... --envfile /etc/caddy/cloudflare.env"| PASS["Valid Config\n+ systemctl restart caddy"]
    PASS --> LIVE["https://app.lab.example.internal -> HTTP 200"]
```

## 1. Symptoms
1. After deploying a new app (e.g., Langfuse or MLflow) on Kubernetes NodePort and updating `/etc/caddy/Caddyfile` in Git, visiting `https://<app>.lab.example.internal/` returns **`404`** from the proxy's fallback block (`Unknown service`).
2. After copying the updated `Caddyfile` onto the proxy container and running a manual validation check over SSH:

```text
provision dns.providers.cloudflare: API token '' appears invalid;
ensure it's correctly entered and not wrapped in braces nor quotes
```

## 2. Diagnostic CLI Commands
```bash
# 1. Confirm the backend NodePort is actually alive from the proxy host
curl -sS -o /dev/null -w "%{http_code}\n" http://<K8S_NODE_HOST>:<NODEPORT>/health

# 2. Check whether the live Caddyfile on the proxy contains the new host route
grep -n "@mlflow\|@langfuse" /etc/caddy/Caddyfile

# 3. Check where systemd loads the Cloudflare DNS-01 API token from
systemctl cat caddy | grep -i EnvironmentFile
```

## 3. Root Cause
Two separate operational traps collided:
1. **Git vs. Live Proxy Drift:** Deploying the Kubernetes workload via GitHub Actions updates the cluster, not the separate reverse-proxy LXC container. Until the updated `Caddyfile` is deployed to `/etc/caddy/Caddyfile` and Caddy reloads, the wildcard `*.lab.example.internal` server block routes unknown subdomains to the `respond 404` catch-all.
2. **Systemd `EnvironmentFile` Not Loaded in Interactive SSH:** The `Caddyfile` references `{env.CF_API_TOKEN}` for Cloudflare DNS-01 Let's Encrypt validation. `systemd` injects `/etc/caddy/cloudflare.env` into the `caddy.service` process, **not** into an interactive root SSH shell. Running `caddy validate` without `--envfile` resolves `{env.CF_API_TOKEN}` to an empty string `""` and fails before `systemctl restart caddy` ever executes.

## 4. Permanent Fix
Always pass `--envfile` when validating Caddy from an interactive shell or automation script, and keep the token file root-owned with `0640` permissions (`root:caddy`):

```bash
# Validate using the exact same EnvironmentFile that systemd uses
caddy validate \
  --config /etc/caddy/Caddyfile \
  --envfile /etc/caddy/cloudflare.env

# Reload gracefully (zero downtime for active TLS sessions)
systemctl reload caddy || systemctl restart caddy
```

## 5. Verification
```bash
# Confirm service status and clean journal logs
systemctl is-active caddy
journalctl -u caddy -n 15 --no-pager

# Strict TLS end-to-end check over private tunnel (no -k / --insecure!)
curl -fsS -o /dev/null -w "%{http_code}\n" https://<app>.lab.example.internal/health
# Expected: 200
```

## Key Takeaway
Never embed API tokens in `Caddyfile`, and never assume `systemd` drop-in `EnvironmentFile=` variables exist in your SSH session — always validate with `caddy validate --config ... --envfile ...`.
