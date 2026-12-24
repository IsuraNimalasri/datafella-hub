# Case 02 — Terraform `bpg/proxmox` 15-Minute Apply Timeout

```mermaid
flowchart LR
    S["Symptom: VM boots in 20s,\nbut terraform apply hangs 15m and fails"] --> D["Diagnose:\nCloud-Init templates lack qemu-guest-agent\nProvider waits forever for guest IP report"]
    D --> F["Fix:\nSet agent { enabled = false }\nUse deterministic static Cloud-Init IPs"]
```

## 1. Symptom
`terraform apply` cloned Ubuntu 24.04 Cloud-Init templates and booted all 3 Kubernetes VMs within seconds, then hung for 15 minutes before timing out waiting for VM network metadata.

## 2. Diagnostic Commands
```bash
# Confirm VM is already running and SSH-reachable while Terraform is still waiting
qm status <VMID>
# Check inside template/VM whether qemu-guest-agent is running
systemctl status qemu-guest-agent
```

## 3. Root Cause
By default, `bpg/proxmox` enables QEMU guest agent polling (`agent { enabled = true }`) to discover assigned IP addresses. Because the base Ubuntu Cloud-Init templates did not install/enable `qemu-guest-agent`, the provider polled until timeout.

## 4. Permanent Fix
Assign deterministic static IPs via `initialization.ip_config` and disable guest-agent polling in `nodes.tf`:
```hcl
agent {
  enabled = false
}
```

## 5. Result
Full 3-node cluster `terraform apply` time dropped from **15-minute timeout** to **~45 seconds**.
