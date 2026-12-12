
# 01 - Architecture

This document describes how the system is designed, why each decision was made, and what happens when parts of it fail.

> Placeholders marked **TODO** must be replaced with the real values of your setup.

## Table of Contents

- [Overview](#overview)
- [Network Diagram](#network-diagram)
- [Virtualization Stack](#virtualization-stack)
- [Components](#components)
- [DNS Query Flow](#dns-query-flow)
- [Design Decisions](#design-decisions)
- [Failure Scenarios](#failure-scenarios)
- [Security Considerations](#security-considerations)
- [Known Limitations](#known-limitations)
- [Future Architecture](#future-architecture)

---

## Overview

The goal is to run Pi-hole as the DNS server of a home network, hosted on a machine that is **not powered on 24/7**. To avoid leaving the network without DNS when that machine is off, the router hands out two DNS servers: Pi-hole as the primary and a public resolver as the secondary.

Pi-hole runs in an LXC container on Proxmox VE, which in turn runs on top of nested virtualization.

## Network Diagram

```mermaid
flowchart TB
    subgraph LAN["Home network 192.168.X.0/24"]
        C1[PC / laptop]
        C2[Phone / tablet]
        C3[Smart TV / IoT]
        REP[Wi-Fi repeater<br/>bridge mode]
        R[Router<br/>DHCP + gateway<br/>192.168.X.1]

        subgraph HOST["Lenovo ThinkPad X270 (VirtualBox)"]
            PVE["Proxmox VE (VM)<br/>192.168.X.Y"]
            PH[LXC: Pi-hole<br/>192.168.X.Z]
            PVE --- PH
        end
    end

    DNS2[Secondary DNS<br/>TODO: e.g. 1.1.1.1]
    UP[Upstream resolver<br/>TODO: Unbound / Cloudflare / Quad9]
    NET[(Internet)]

    C1 --> R
    C2 --> REP --> R
    C3 --> R
    R -->|"DHCP offers DNS1 = Pi-hole, DNS2 = public"| C1
    C1 -.->|DNS queries| PH
    C1 -.->|fallback| DNS2
    PH --> UP --> NET
    DNS2 --> NET
    R --> NET
```


## Virtualization Stack

Layers from the physical hardware up to the DNS service:

```mermaid
flowchart TB
    HW[Physical hardware<br/>Lenovo ThinkPad X270]
    L1[Layer 1: Host OS TODO<br/>+ VirtualBox TODO version]
    L2[Layer 2: Proxmox VE TODO version<br/>running as a VirtualBox VM]
    L3[Layer 3: LXC container<br/>Debian TODO]
    SVC[Pi-hole + FTL]

    HW --> L1 --> L2 --> L3 --> SVC
```

**Nested virtualization:** Proxmox VE runs as a VM inside VirtualBox on a ThinkPad X270. For Proxmox to offer KVM virtualization, VT-x must be enabled in the laptop BIOS/UEFI and nested virtualization must be enabled for the VM in VirtualBox (Settings > System > Processor > *Enable Nested VT-x/AMD-V*).

**Networking:** the Proxmox VM uses a VirtualBox **bridged adapter**, so it gets an address on the home LAN. Because the Pi-hole container sits behind the Proxmox VM with its own virtual network interface, the adapter must also allow traffic for MAC addresses other than the VM's own (VirtualBox: *Promiscuous Mode: Allow All*). TODO: confirm the exact settings you used and whether the laptop is connected by Ethernet or Wi-Fi (bridging over Wi-Fi is often unreliable with several MAC addresses behind one adapter).

> Note: LXC containers share the kernel of the Proxmox host and do not use hardware virtualization themselves. Nested virtualization is only required if you also want to run full KVM virtual machines inside Proxmox. Pi-hole alone does not need it, so it is worth documenting why this setup uses it (for example, to practice with Proxmox without dedicating hardware to it).

## Components

| Component | Value |
|---|---|
| Physical host | Lenovo ThinkPad X270 (TODO: CPU, RAM, disk) |
| Host OS | TODO |
| Outer hypervisor | VirtualBox TODO version |
| VirtualBox network mode | Bridged adapter (TODO: Ethernet or Wi-Fi, promiscuous mode) |
| Hypervisor | Proxmox VE TODO |
| Proxmox VM resources | TODO vCPU, TODO GB RAM, TODO GB disk |
| Proxmox IP | `192.168.X.Y` |
| Pi-hole container type | LXC (unprivileged) |
| Container OS | Debian TODO |
| Container resources | 1 vCPU, 512 MB RAM, TODO GB disk |
| Pi-hole IP | `192.168.X.Z` (static, plus DHCP reservation on the router) |
| Pi-hole version | v6 (TODO: exact version) |
| Upstream DNS | TODO |
| Secondary DNS (router) | TODO |
| Router | TODO (model) |
| Wi-Fi repeater | TODO (model), bridge mode |

## DNS Query Flow

1. A client connects to the network (directly or through the repeater) and requests an IP via DHCP.
2. The router answers with the client IP, gateway, and two DNS servers: Pi-hole (primary) and a public resolver (secondary).
3. When the client resolves a name:
   - **Pi-hole is up:** the query goes to Pi-hole. If the domain is in a blocklist, Pi-hole answers with a blocked response. Otherwise it forwards the query to the upstream resolver, caches the answer, and returns it to the client.
   - **Pi-hole is down:** the query times out and the client falls back to the secondary DNS, so the network keeps working without ad blocking.

## Design Decisions

| Decision | Chosen | Alternatives considered | Reason |
|---|---|---|---|
| Container type | LXC | Full VM | Much lower resource usage (about 512 MB RAM) and faster boot; Pi-hole does not need its own kernel. |
| IP addressing | Static IP inside the container + DHCP reservation | Plain DHCP | A DNS server must always be at the same address, since clients and the router point to it. |
| Fallback strategy | Public secondary DNS on the router | No secondary; second Pi-hole | Keeps the network working when the host is off, with no extra hardware. A second Pi-hole is planned (see [Future Architecture](#future-architecture)). |
| Where DNS is configured | Router DHCP | Per-device DNS settings | One change covers all devices, including those that cannot be configured manually. |
| Proxmox inside VirtualBox | Nested virtualization on a laptop | Bare-metal Proxmox on a dedicated machine | No dedicated hardware available (TODO: confirm). It keeps the laptop usable for everyday tasks, at the cost of performance and more complex networking. |

## Failure Scenarios

| Scenario | Effect | Mitigation |
|---|---|---|
| Laptop powered off, asleep or hibernating | Pi-hole unavailable, no ad blocking | Secondary DNS keeps name resolution working. Consider disabling sleep while the Pi-hole is needed. |
| VirtualBox VM not started | Proxmox and Pi-hole unavailable | Start the VM manually or automate it at login (TODO). |
| Pi-hole container stopped or crashed | Same as above | Enable `Start at boot` and monitor the container. |
| Proxmox fails to boot | Same as above | Keep a backup of the container configuration. |
| Router offline | No DHCP and no internet | Outside the scope of this project. |
| Secondary DNS unreachable while Pi-hole is down | No name resolution | Choose a reliable public resolver. |
| Pi-hole IP changes | Clients point to a wrong address | Static IP and DHCP reservation. |

## Security Considerations

- **Web interface exposure:** the Pi-hole admin panel is only reachable from the LAN and is not exposed to the internet.
- **Strong password** for the admin interface (`pihole setpassword`).
- **Unprivileged LXC** to limit the impact of a container compromise.
- **No open resolver:** Pi-hole should only answer queries from the local network. Do not forward DNS ports on the router.
- **Updates:** keep Proxmox, the container OS, and Pi-hole updated.
- **Backups:** scheduled snapshots or backups of the container in Proxmox.
- **Sensitive data:** public IPs, MAC addresses, tokens, and passwords must not be committed to this repository.

## Known Limitations

- With a public secondary DNS, some clients use it even when Pi-hole is available, so blocking is not guaranteed at 100%.
- Ad blocking is unavailable whenever the host machine is off.
- Some devices ignore the DNS from DHCP (for example, those with hardcoded DNS or DNS over HTTPS enabled), so they bypass Pi-hole.
- Nested virtualization (ThinkPad > VirtualBox > Proxmox > LXC) adds overhead and makes networking more complex than a bare-metal install.
- The whole stack depends on the laptop being on and on the VirtualBox VM running, so availability is lower than a dedicated device.

## Future Architecture

Planned evolution once a Raspberry Pi is available:

```mermaid
flowchart LR
    R[Router DHCP]
    P1[Pi-hole 1<br/>LXC on Proxmox]
    P2[Pi-hole 2<br/>Raspberry Pi<br/>always on]
    SYNC[Nebula-sync]

    R -->|DNS1| P1
    R -->|DNS2| P2
    P1 <--> SYNC <--> P2
```

- Both Pi-holes are handed out by the router, so blocking continues when the Proxmox host is off.
- Blocklists, allowlists, and settings are kept in sync with Nebula-sync.
- Unbound as a local recursive resolver on both instances.
- Monitoring of both instances with Grafana.

---

Previous: [README](../README.md) | Next: [02 - Proxmox installation](02-proxmox-installation.md)
- Monitoring of both instances with Grafana.

---

Previous: [README](../README.md) | Next: [02 - Proxmox installation](02-proxmox-installation.md)
