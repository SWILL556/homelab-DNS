# Phase 4 Pilot Log (2026-12-06 → 2026-12-13)

Devices: admin laptop (Wi-Fi), phone (iPhone). Family remains on Xfinity Wi-Fi.
BE400 DHCP DNS set to Primary 192.168.10.11, Secondary 192.168.10.21 on 2026-12-06.

## Tests
| Test | Result | Evidence |
|---|---|---|
| T8 No IPv6 bypass | ✅ Pass | Laptop `ipconfig /all`: DNS servers 192.168.10.11 and 192.168.10.21 only — no IPv6 or ISP DNS |
| T4 Failover — pihole1 rebooted | ✅ Pass | 2-min lookup loop (DNS cache flushed each lookup): 0 FAIL lines; pihole2 query log showed the laptop's lookups during the outage |
| T4 Failover — pihole2 rebooted | ✅ Pass | 2-min lookup loop: 0 FAIL lines |
| T5 Ads — laptop | ✅ Pass  | Sites tried: 5|
| T5 Ads — phone | ✅ Pass | Sites tried: 5|
| NFR-2 Speed during normal use | | (optional re-run with v1.2 method) |

## Bypass checks
- Phone: iCloud Private Relay **off** → Safari uses network DNS ✅
- Laptop browser: Secure DNS **on, "use current service provider"** → uses the network's DNS (the Pi-holes) ✅
  (A named provider such as Cloudflare would bypass Pi-hole.)

## Issues found
| Date | Device | Symptom | Blocked domain | Action |
|---|---|---|---|---|
| | | | | |

## Exit criteria for Phase 5 (cutover)
- [ ] 3+ days of normal use without unresolved issues (earliest: 2026-12-09)
- [ ] T5 completed (laptop + phone; TV or deferred)
- [ ] All allowlist changes synced pihole1 → pihole2
