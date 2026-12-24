# Case 01 — VXLAN Overlay MTU `1450` PMTU Blackhole (`apt` / TLS Hangs)

```mermaid
flowchart LR
    S["Symptom: SSH works,\nbut apt-get & HTTPS downloads hang forever"] --> D["Diagnose:\nping -M do -s 1422 -> OK\nping -M do -s 1472 -> 100% packet loss"]
    D --> F["Fix:\nGuest NIC MTU 1450 + Netplan\nCalico veth_mtu: 1400 + APT ForceIPv4"]
```

## 1. Symptom
- Interactive SSH sessions to newly provisioned Ubuntu 24.04 Kubernetes VMs connected instantly (small packets).
- Running `apt-get update` or downloading container images stalled indefinitely (large TLS/TCP frames).

## 2. Diagnostic Commands
```bash
# Check interface MTU inside the VM (was 1500 instead of 1450!)
ip link show eth0

# Prove Path MTU (PMTU) blackhole using Do-Not-Fragment (-M do)
ping -c 3 -M do -s 1422 <GATEWAY_OR_EXTERNAL_TARGET>   # 1422 + 28 = 1450 bytes -> PASS
ping -c 3 -M do -s 1472 <GATEWAY_OR_EXTERNAL_TARGET>   # 1472 + 28 = 1500 bytes -> 100% LOSS
```

## 3. Root Cause
VXLAN encapsulation adds 50 bytes of outer header overhead, reducing the overlay bridge MTU from `1500` to **`1450`**. Ubuntu VMs booted with default `eth0` MTU `1500`, so full-size TCP/TLS packets were silently dropped.

## 4. Permanent Fix
1. Set `mtu = 1450` on the Terraform Proxmox VM network device.
2. Persist via Ansible Netplan drop-in (`/etc/netplan/99-k8snet-mtu.yaml`, `mtu: 1450`) and immediate `ip link set dev eth0 mtu 1450`.
3. Set Calico CNI `veth_mtu: "1400"` (50 bytes below `1450` for pod encapsulation).
4. Force IPv4 for APT on IPv4-only overlays (`/etc/apt/apt.conf.d/99-force-ipv4`: `Acquire::ForceIPv4 "true";`).

## 5. Verification
```bash
ip link show eth0 | grep mtu          # -> mtu 1450
sudo apt-get update && echo "APT OK"  # Completes in seconds
```
