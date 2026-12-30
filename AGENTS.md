# AGENTS.md — Agent Guidelines & Repository Memory

Welcome to `kimis-fluxcd`. This file provides instructions, architecture context, and operational rules for AI agents working in this repository.

---

## 1. Repository Architecture & Layout

This is a multi-cluster GitOps repository managed by **FluxCD**:

* **`clusters/`**: Cluster bootstrap and root Flux configurations.
  * `clusters/homelab/`: Local homelab cluster definitions (`apps.yaml`, `infrastructure.yaml`, `flux-system/`).
  * `clusters/vps/`: Public VPS cluster definitions (`apps.yaml`, `infrastructure.yaml`, `flux-system/`).
* **`infrastructure/`**: Foundational cluster resources (storage classes, persistent volume claims, namespaces).
* **`apps/`**: Workloads and services split across environments:
  * `apps/homelab/`: Local services (CoreDNS, Jellyfin media, Homepage, Rathole client).
  * `apps/vps/`: Public edge services (Rathole server, Traefik ingress).
* **`docs/`**: Centralized documentation, architecture notes, and troubleshooting runbooks.

### Network Architecture
* **Public Domain**: Target address is `kimimueller.de`.
* **NAT Traversal**: Services hosted on the `homelab` cluster are tunneled to the public `vps` cluster using **Rathole**.
* **Ingress (Dual-Traefik Setup)**: 
  * **VPS Traefik**: Terminates TLS locally for the apex domain `kimimueller.de` (Hugo Blog) via Let's Encrypt. Forwards all other web traffic (`*.kimimueller.de`) via TCP/TLS passthrough to the Rathole server.
  * **Homelab Traefik**: Acts as the L7 Ingress Controller for homelab services, receiving tunneled traffic from the Rathole client and terminating TLS locally.

---

## 2. Core Operational Rules

1. **Declarative & Valid Kustomize Hierarchy**:
   * Every new resource (`Deployment`, `Service`, `ConfigMap`, etc.) must be referenced in its directory's `kustomization.yaml`.
   * Parent `kustomization.yaml` files must include child directories.
   * Do not commit invalid YAML or broken references.
2. **Cluster Context Awareness**:
   * Distinguish between `homelab` (internal network, behind NAT) and `vps` (public IP, edge routing).
   * Do not assume public cluster ingress is directly reachable on homelab workloads; use Rathole client/server pairs.
3. **Documentation Placement**:
   * Place architecture guides, setup walkthroughs, and operational runbooks in `docs/`.
   * Keep manifest directories clean of standalone documentation files unless explicitly requested.
4. **Git Workflow — No Direct Pushes to `main`**:
   * Never push commits directly to the `main` branch.
   * Always create and work on dedicated feature or bugfix branches (e.g. `feat/<topic>`, `fix/<topic>`, where patterns like `fix/xyz` are meant purely as illustrative placeholders).
   * Submit changes via Pull Requests for review before Flux reconciles `main` into the clusters.

---

## 3. Self-Improvement & Documentation Evolution

Agents are explicitly authorized and expected to keep this repository self-documenting and maintainable:

1. **Document Known Quirks & Solutions**:
   * Whenever you diagnose an obscure issue, edge case, or environment quirk (e.g. non-root container permissions, protocol mismatches, DNS forwarder behaviors), document it in a relevant file inside `docs/` (or update existing docs such as `docs/networking.md`).
2. **Update This File (`AGENTS.md`)**:
   * If you discover a reusable pattern, design principle, or recurring mistake that future agents must avoid, add it to the **"Learned Patterns & Operational Quirks"** section below.
   * If an instruction in this file becomes obsolete due to architecture changes, update or prune it.
3. **Propose Improvements**:
   * When making changes, identify areas where documentation or repository layout can be clarified, and propose or implement clean documentation updates.

---

## 4. Learned Patterns & Operational Quirks

*(Agents: append new hard-won operational discoveries and rules below as they are verified.)*

* **Rathole Port Binding**:
  * Rathole Docker images run as non-root (UID/GID 1000).
  * Do not bind `bind_addr` directly to ports < 1024 inside the container. Use unprivileged ports (e.g. `8080`, `8443`) and let the Kubernetes `Service` map port `80`/`443` to targetPort `8080`/`8443`.
* **Rathole Protocol Definitions**:
  * Any UDP service (e.g., WireGuard) must explicitly declare `type = "udp"` in both server and client configurations; otherwise Rathole defaults to TCP and drops data channels.
  * The Fritz!Box assigns a random UDP port (`5xxxx`) when the first WireGuard peer is created (and keeps it until *all* WG peers are deleted). If all peers on the Fritz!Box are recreated, update `local_addr` in `apps/homelab/rathole-client/rathole-client.toml` while external clients keep using `kimimueller.de:51820`.
* **CoreDNS Forwarding**:
  * CoreDNS forwarders should support dual-stack (IPv4 & IPv6) where applicable.
* **Traefik Edge Routing Split (VPS)**:
  * When hosting edge workloads (like Hugo) on the VPS alongside Rathole TLS passthrough, the TCP passthrough router (`rathole-https`) must not use a broad `HostSNI('*')`. It must explicitly match subdomains (`HostSNI('*.kimimueller.de', '*.*.kimimueller.de')`) so that apex domain TLS connections are terminated by Traefik rather than forwarded blindly.
* **Internal vs. Public Ingress Resource Separation**:
  * Do not combine internal LAN hostnames (`*.homelab.fritz.box`, `*.homelab.home`) with public Let's Encrypt TLS annotations (`traefik.ingress.kubernetes.io/router.tls: "true"` or `certresolver: letsencrypt`) on the same `Ingress` resource. Traefik annotations apply to the entire resource, which removes the port 80 HTTP router (returning 404) and attempts ACME challenges for non-public domains. Separate public and local endpoints into distinct `Ingress` manifests.
* **Homepage Ingress Discovery & ConfigMounts**:
  * Homepage in `mode: cluster` requires `ingress: true` in `kubernetes.yaml` to discover Ingress resources annotated with `gethomepage.dev/enabled: "true"`.
  * Mount individual configuration files (`kubernetes.yaml`, `settings.yaml`, `widgets.yaml`, `services.yaml`) via `subPath` so `/app/config/logs` remains writable on the container filesystem.
* **Tailscale `containerboot` in Kubernetes**:
  * `tailscale/tailscale` defaults `TS_KUBE_SECRET` to `"tailscale"` when running inside Kubernetes, requiring Secret RBAC (`get`/`update`) even if `TS_STATE_DIR` is mounted on a PVC. Set `TS_KUBE_SECRET: ""` when persisting state to a PVC via `TS_STATE_DIR`.
* **AdGuard Home Seed Config, Dual-Stack & RWO PVCs**:
  * Use `strategy: { type: Recreate }` on deployments mounting `ReadWriteOnce` PVCs (`adguard-conf`, `adguard-work`) so rolling updates don't stall on multi-attach.
  * Seed `/opt/adguardhome/conf/AdGuardHome.yaml` from a ConfigMap via an `initContainer` only when missing, so edits made in the Web UI persist; resolve `coredns.coredns.svc.cluster.local` to an IPv4 address for the `[/home/fritz.box/]<ip>:53` upstream rule (AdGuard Home expects IP addresses for plain DNS upstreams) and update that IP in-place on restarts.
  * In `AdGuardHome.yaml`, set `bind_hosts: ["0.0.0.0"]` only — on Linux this opens a dual-stack `[::]:53` socket; adding `"::"` causes a double-bind failure.
* **Flux `wait: true` + `prune: true` Port-53 ServiceLB Handoff**:
  * When migrating K3s ServiceLB hostPort 53 between services in `apps/homelab/` (`clusters/homelab/apps.yaml` has `wait: true` and `prune: true`), switch the old service to `type: ClusterIP` in-place rather than deleting its directory so hostPort 53 is released during the apply phase before Flux waits for the new `LoadBalancer` service.

