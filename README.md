# pihole-proxmox

Pi-hole deployed in an LXC container on Proxmox VE (with nested virtualization), with a fallback DNS configured on the router so the network keeps resolving names when the host machine is powered off.

> Homelab project to learn and document how to set up and operate a DNS server with ad blocking. Coming soon: a second Pi-hole on a Raspberry Pi, with synchronization between both.

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Pi-hole](https://img.shields.io/badge/Pi--hole-v6-red)
![Proxmox](https://img.shields.io/badge/Proxmox%20VE-TODO-orange)

---

## Table of Contents

- [Goal](#goal)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Installation Overview](#installation-overview)
- [Router Configuration (Primary and Secondary DNS)](#router-configuration-primary-and-secondary-dns)
- [Tests Performed](#tests-performed)
- [Issues Encountered and Solutions](#issues-encountered-and-solutions)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Repository Structure](#repository-structure)
- [License](#license)

---

## Goal

- Set up a working Pi-hole as the DNS server for the whole home network.
- Run it on Proxmox VE to practice virtualization, networking and container management.
- Make the service **tolerant to shutdowns**: the machine hosting Proxmox is not on 24/7, so the network must not lose DNS when it is turned off.
- Document the whole process, including mistakes, in a reproducible way.

## Architecture

```mermaid
flowchart LR
    C[Network clients<br/>PC, phone, TV...] -->|DHCP: DNS1 + DNS2| R[Router]
    R -->|Primary DNS| P[Pi-hole<br/>LXC on Proxmox]
    R -->|Secondary DNS| X[Public DNS<br/>fallback]
    P -->|upstream| U[Upstream DNS<br/>TODO: Unbound / Cloudflare / Quad9]
    X --> I[(Internet)]
    U --> I
```

| Component | Details |
|---|---|
| Host machine | TODO (machine, CPU, RAM) |
| Hypervisor | Proxmox VE TODO (version) |
| Nested virtualization | TODO (explain the scenario: is Proxmox running inside another VM?) |
| Pi-hole container | LXC, Debian TODO, 1 vCPU, 512 MB RAM, TODO GB disk |
| Pi-hole IP | `192.168.X.X` (static / DHCP reservation) |
| Secondary DNS | TODO (e.g. 1.1.1.1) |

## Requirements

- A machine running Proxmox VE with access to its web interface.
- If using nested virtualization: virtualization extensions (VT-x / AMD-V) enabled and exposed to the machine running Proxmox.
- A router that lets you set DNS servers in its DHCP settings.
- Basic Linux and networking knowledge.

## Installation Overview

Full details in the [`docs/`](docs/) folder.

1. **Proxmox VE**: installation and network setup (`vmbr0` bridge). → [`docs/02-proxmox-installation.md`](docs/02-proxmox-installation.md)
2. **LXC container**: creation from a Debian template, minimal resources, static IP. → [`docs/03-pihole-installation.md`](docs/03-pihole-installation.md)
3. **Pi-hole**: installation, initial configuration, blocklists.
4. **Router**: primary and secondary DNS configuration. → [`docs/04-router-dns-configuration.md`](docs/04-router-dns-configuration.md)
5. **Tests** for blocking and shutdown behavior. → [`docs/05-testing-and-troubleshooting.md`](docs/05-testing-and-troubleshooting.md)

### Key Commands

```bash
# Install Pi-hole inside the container
curl -sSL https://install.pi-hole.net | bash

# Change the web interface password
pihole setpassword
```

> Always review a script before running it if you are not familiar with its contents.

## Router Configuration (Primary and Secondary DNS)

- **Primary DNS:** Pi-hole IP address.
- **Secondary DNS:** public DNS server (TODO: which one).

**Why this design:** when the machine running Proxmox is turned off, Pi-hole stops responding. With a secondary DNS, the network keeps resolving names and does not lose internet access.

**Accepted trade-off:** many operating systems do not treat the secondary DNS as a pure backup and use it alternately instead. This means some queries may bypass Pi-hole and not be blocked. See [Known Limitations](#known-limitations).

## Tests Performed

- [ ] Normal domain resolution through Pi-hole (`dig @192.168.X.X example.com`).
- [ ] Blocking of an ad domain (should return `0.0.0.0` or equivalent).
- [ ] Dashboard check confirming that clients are querying Pi-hole.
- [ ] Verify that clients connected through the Wi-Fi repeater (bridge mode) use Pi-hole.
- [ ] Shutting down the container / Proxmox and verifying clients still resolve names.
- [ ] Recovery time after shutdown (how many seconds until clients use the secondary DNS).
- [ ] Full reboot and check that the LXC starts automatically (`Start at boot`).

Screenshots in [`img/screenshots/`](img/screenshots/).

## Issues Encountered and Solutions

> This section is filled in as the project progresses. Example format:

| Issue | Cause | Solution |
|---|---|---|
| TODO | TODO | TODO |

## Known Limitations

- **Blocking is not guaranteed 100%** while the secondary DNS is a public server: some clients will use it even when Pi-hole is available.
- **Availability tied to the host machine:** if the host is off, there is no ad blocking (only name resolution thanks to the secondary DNS).
- **Nested virtualization:** lower performance and more complex networking than a bare-metal installation.

## Roadmap

- [ ] Complete and documented Pi-hole installation on Proxmox.
- [ ] Scheduled container backups.
- [ ] Unbound as a local recursive resolver.
- [ ] Second Pi-hole on a Raspberry Pi.
- [ ] Synchronization between instances (Nebula-sync).
- [ ] Metrics monitoring (Grafana).
- [ ] Final network diagram.

## Repository Structure

```
pihole-proxmox/
├── README.md
├── LICENSE
├── docs/
│   ├── 01-architecture.md
│   ├── 02-proxmox-installation.md
│   ├── 03-pihole-installation.md
│   ├── 04-router-dns-configuration.md
│   ├── 05-testing-and-troubleshooting.md
│   └── 06-future-improvements.md
├── img/
│   ├── network-diagram.png
│   └── screenshots/
├── config/
└── scripts/
```

## License

Distributed under the MIT License. See the [`LICENSE`](LICENSE) file.

---

Author: [@kattttt-01](https://github.com/kattttt-01)
