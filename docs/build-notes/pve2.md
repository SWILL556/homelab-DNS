# pve2 — Proxmox on Dell OptiPlex 7060 Micro (Phase 3A, 2026-12-01)

## Hardware
| Item | Value |
|---|---|
| CPU | Intel Core i3-8100T @ 3.10 GHz (4 cores) |
| RAM | 8 GB DDR4 |
| Storage | ~512 GB SATA SSD (/dev/sda) |
| BIOS | 1.32.0 — Intel VT-x and VT-d enabled |
| Prior state | Windows at first-time setup (factory reset, no data) |

## Install (Proxmox VE 9.2-1 ISO)
| Setting | Value |
|---|---|
| Filesystem | ext4 (not ZFS — ZFS uses RAM for cache; only 8 GB) |
| Hostname | pve2.home.arpa |
| IP / Gateway / DNS | 192.168.10.20/24 / 192.168.10.1 / 192.168.10.1 |
| Management NIC | nic0 → sw1 Gi0/2 |
| Time zone | America/Los_Angeles |


## Post-install
- Disabled enterprise repositories (PVE + Ceph); added No-Subscription repository.
- Updated via GUI (Refresh → Upgrade).
- Verified: ping from laptop, web UI at https://192.168.10.20:8006.

## RAM budget
| Workload | Approx. RAM |
|---|---|
| Proxmox | 1.5–2 GB |
| pihole2 | 0.5 GB |
| Jellyfin (planned) | 2–3 GB |
| Vaultwarden (planned) | 0.25 GB |
| **Total** | ~5–6 GB of 8 GB |

Future: a 16 GB upgrade is likely before the media server project.
