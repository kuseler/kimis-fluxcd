# AdGuard Home (Network-Wide DNS Ad Blocker)

AdGuard Home runs on the `homelab` K3s cluster (`apps/homelab/adguard/`) as the primary LAN and VPN DNS server on `192.168.1.80:53`, forwarding local `*.home` and `*.fritz.box` queries to the internal CoreDNS `ClusterIP` service.

---

## 1. Architecture

```text
LAN / WireGuard / Tailscale clients
        │
        ▼  (192.168.1.80:53 UDP/TCP)
   AdGuard Home (LoadBalancer, externalTrafficPolicy: Local)
        ├── Blocks ads/trackers using configured filter lists
        ├── *.home, *.fritz.box  ──▶  CoreDNS (ClusterIP, coredns.coredns.svc.cluster.local:53)
        │                               └── Rewrites *.homelab.* → 192.168.1.80, *.home → *.fritz.box
        ├── Local rDNS (PTR)     ──▶  Fritz!Box (192.168.1.1:53)
        └── External queries     ──▶  Quad9 DoH (dns.quad9.net) & Cloudflare DoH (cloudflare-dns.com)
```

* **Config Persistence**: `adguard-conf` (`128Mi` RWO PVC) stores `/opt/adguardhome/conf/AdGuardHome.yaml`, and `adguard-work` (`1Gi` RWO PVC) stores query logs, statistics, and downloaded filter lists.
* **Seed Config & CoreDNS IP Resolution**: An `init-config` init container resolves `coredns.coredns.svc.cluster.local` to its IPv4 ClusterIP (AdGuard Home validates plain DNS upstreams as IP addresses rather than hostnames). On first start, it seeds `AdGuardHome.yaml` from the `adguard-seed-config` ConfigMap; on subsequent restarts, it preserves UI edits and only refreshes the `[/home/fritz.box/]<ip>:53` upstream entry if CoreDNS's ClusterIP changes.
* **Default Blocklist**: The official **AdGuard DNS filter** (`filter_1.txt`) is enabled by default; **AdAway Default Blocklist** (`filter_2.txt`) is pre-listed and disabled.
* **Immediate DNS Availability**: `users: []` skips the first-run setup wizard so port 53 starts serving immediately after Flux reconciles.

---

## 2. Web UI & Recommended Settings

The admin UI is exposed **internally only** (no public internet/VPS ingress):

* `http://adguard.homelab.home`
* `http://adguard.homelab.fritz.box`

It is also auto-discovered by Homepage under the **Infrastructure** group.

### Optional Web Login Password
Because `users: []` skips the setup wizard, the Web UI starts without authentication (reachable only on LAN/VPN). To add a login password later, generate a bcrypt hash and add an entry under `users:` in `/opt/adguardhome/conf/AdGuardHome.yaml` (while the pod is stopped, or restart right after), e.g.:

```yaml
users:
  - name: admin
    password: "<bcrypt-hash>"
```

### Adding Extra Blocklists
In the Web UI, go to **Filters → DNS blocklists → Add blocklist → Choose from the list** to enable stronger curated lists if desired (for example, **HaGeZi's Pro Blocklist** or **OISD Blocklist Big**).

---

## 3. Router & VPN Client Setup

### Fritz!Box (LAN & WireGuard VPN)
1. **IPv4 Local DNS**: In the Fritz!Box UI, open **Home Network → Network → Network Settings → IPv4 Settings** and set **Local DNS server** to `192.168.1.80`.
2. **IPv6 DNS (Important)**: Open **IPv6 Settings** and either set the **Local DNSv6 server** to the homelab NixOS node's IPv6 address (ULA/link-local) or disable Fritz!Box's IPv6 DNS server advertisement. Otherwise, IPv6-capable devices may bypass AdGuard Home via the Fritz!Box's own IPv6 DNS resolver.
3. **WireGuard VPN**: Fritz!Box WireGuard peers automatically inherit the Fritz!Box's local DNS settings, so no separate WireGuard DNS change is required.

### Tailscale
To give Tailscale clients adblocking from anywhere without exposing AdGuard Home publicly:

1. Ensure the `192.168.1.0/24` subnet route is approved in the [Tailscale Admin Console](https://login.tailscale.com/admin/machines) (see [tailscale.md](./tailscale.md)).
2. Open **DNS** in the Tailscale Admin Console.
3. Under **Nameservers**, add a custom nameserver: `192.168.1.80`.
4. Enable **Override DNS servers** (previously "Override local DNS").

---

## 4. Verification

```bash
# Check pod and services
kubectl -n adguard get pods,svc

# Confirm adblocking (should return 0.0.0.0)
dig @192.168.1.80 doubleclick.net

# Confirm internal CoreDNS rewrite still works (should return 192.168.1.80)
dig @192.168.1.80 adguard.homelab.home

# Confirm Web UI responds via Homelab Traefik
curl -I http://adguard.homelab.home
```
