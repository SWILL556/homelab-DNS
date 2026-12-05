# Pi-hole x2 — Build Notes (Phase 3B/3C, 2026-12-02 to 2026-12-04)

## Summary
| | pihole1 (master) | pihole2 (replica) |
|---|---|---|
| Host | pve (GMKtec) | pve2 (OptiPlex) |
| Container ID | 101 | 201 |
| IP | 192.168.10.11/24 | 192.168.10.21/24 |
| Web admin | http://192.168.10.11/admin | http://192.168.10.21/admin |

**ID convention:** 1xx = guests on pve, 2xx = guests on pve2.

## Container settings (both)
| Setting | Value |
|---|---|
| Type | Unprivileged LXC (root in container ≠ root on host) |
| Template | debian-13-standard |
| Resources | 1 core, 512 MB RAM, 512 MB swap, 8 GB disk |
| Network | vmbr0, static IPv4, gateway 192.168.10.1, no IPv6 (D6) |
| DNS (container itself) | 192.168.10.1, search domain home.arpa |
| Start at boot | Yes |

Requirements checked against Pi-hole docs: supported Debian, 512 MB RAM, ≥2 GB disk (4 GB recommended), static IP.

## Install steps
1. `apt update && apt full-upgrade -y` and `apt install -y curl`
2. Download, review, then run the installer (not piped straight into bash):
   `curl -sSL https://install.pi-hole.net -o basic-install.sh` → `less basic-install.sh` → `bash basic-install.sh`
3. Installer choices: upstream DNS custom `9.9.9.9,1.1.1.1` (D8), default blocklist,
   web interface on, query logging on, privacy level 0.
4. Web admin password set with `pihole setpassword` (keeps it off the screen).

## Issue: NTP "Insufficient permissions"
- **Symptom:** Pi-hole diagnosis: `Failed to adjust time during NTP sync: Insufficient permissions`
- **Cause:** Pi-hole v6 has a built-in NTP client. Unprivileged containers can't set the clock — the host owns it.
- **Fix:** disabled Pi-hole's NTP client and server (the host already keeps time):
  ```
  pihole-FTL --config ntp.sync.active false
  pihole-FTL --config ntp.ipv4.active false
  pihole-FTL --config ntp.ipv6.active false
  ```
- **Rejected fix:** making the container privileged (weakens isolation from the host).

## Sync procedure (runbook)
pihole1 is the **master**. Never change pihole2 directly — the two would drift apart.
1. Make the change on pihole1.
2. pihole1 → Settings → Teleporter → **Export** (zip).
3. pihole2 → Settings → Teleporter → **Import** (all boxes checked).
4. Verify on pihole2: Domains on Lists matches pihole1; spot-check the change.
5. Delete the zip or move it to private backup storage. **Never commit it** (it contains the admin password hash).

Notes:
- The web admin password is shared after import (stored in Pi-hole's config).
- Container root passwords are separate (Linux accounts, not copied).
- Lost container root password → from the host: `pct enter <ID>` then `passwd`.

## Future improvements
- Automate sync (manual Teleporter for v1).
- Proxmox firewall rules (net0 has firewall=1; datacenter firewall is currently off).
