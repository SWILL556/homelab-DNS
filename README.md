# Homelab DNS — Network-Wide Ad Blocking with Redundant Pi-holes

**Status:** 🟡 Phase 3 of 5 complete — both DNS servers built and tested; pilot next.

## The problem
Ads and trackers on every device in the house — phones, laptops, and TVs — slow pages down,
track activity across sites, and can deliver malware (malvertising). Per-device ad blockers
don't work on TVs and must be installed everywhere.

## The solution
Two Pi-hole DNS servers block ad and tracker domains for every device on the network.
They run on **separate physical hosts**, so if one fails, the other keeps the house online.
The new network is built **beside** the existing one so the family isn't affected until cutover.

## Architecture
```
Internet
   │
Xfinity gateway (ISP)
   │
TP-Link Archer BE400 ── router, DHCP, Wi-Fi ── 192.168.10.1
   │
Cisco Catalyst 3560-CX (sw1) ── 192.168.10.2
   ├── GMKtec M6 Ultra — Proxmox "pve" (192.168.10.10)
   │      └── pihole1 (LXC) ── 192.168.10.11   ← master
   └── Dell OptiPlex 7060 — Proxmox "pve2" (192.168.10.20)
          └── pihole2 (LXC) ── 192.168.10.21   ← replica (Teleporter sync)
```
See the full diagram: [network diagram](docs/network-diagram.drawio.png)

## Technologies
Proxmox VE 9.2 · LXC containers · Debian 13 · Pi-hole v6 · Cisco IOS (Catalyst 3560-CX) ·
TP-Link Archer BE400 · DNS · DHCP · VLAN-ready addressing · Windows PowerShell for testing

## Key design decisions
- **Two Pi-holes on separate hardware** so DNS survives a host failure (NFR-1).
- **Unprivileged LXC containers** — lightweight and isolated from the host.
- **BE400 as house router/DHCP** — the ISP gateway can't hand out custom DNS servers.
- **IPv6 off on the LAN** — prevents devices from bypassing Pi-hole via IPv6 DNS.
- **Upstream DNS:** Quad9 (primary), Cloudflare (secondary).

Full reasoning: [design](docs/design.md)

## Documentation
| Doc | Contents |
|---|---|
| [Requirements](docs/requirements.md) | What the system must do + acceptance tests |
| [Design](docs/design.md) | Decisions D1–D9 and build order |
| [IP plan](docs/ip-plan.md) | Address plan for 192.168.10.0/24 |
| [Test results](docs/test-results.md) | Phase 3 acceptance tests and lessons learned |
| [sw1 Day 0](docs/build-notes/sw1-day0.md) | Used Cisco switch: wipe, baseline, SSH ticket |
| [BE400](docs/build-notes/be400.md) | Router LAN/DHCP configuration |
| [pve2](docs/build-notes/pve2.md) | Proxmox install on the OptiPlex |
| [Pi-hole](docs/build-notes/pihole.md) | Both Pi-holes, NTP issue, sync runbook |

## Progress
- [x] Requirements and design
- [x] Phase 1 — Switch Day 0, BE400 LAN, rack + cabling
- [x] Phase 2 — Lab moved to 192.168.10.0/24
- [x] Phase 3 — pve2, pihole1 + pihole2, sync, acceptance tests
- [ ] Phase 4 — Pilot (admin devices only)
- [ ] Phase 5 — Cutover (whole house)

## Troubleshooting highlights
- **SSH to a Cisco switch failed** ("no matching key exchange method") → older IOS only offers
  SHA-1 algorithms; enabled them for that one host only and documented the accepted risk.
- **Server could reach the switch but not the router** → the switch's MAC address table showed the
  router's *WAN* MAC on the uplink port → the wall cable was patched into the ISP gateway, not the router.
- **DNS "failed" a speed test at 509 ms** → the first measurement included PowerShell loading its DNS
  tool; with a warm-up, lookups were 28–53 ms. Updated the test method.

## Security notes
No passwords, public IP addresses, or configuration backups are stored in this repository.
