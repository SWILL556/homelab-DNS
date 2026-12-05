# Acceptance Test Results — Phase 3 (2026-12-04)

Tested from the admin laptop (Windows PowerShell), Windscribe VPN off.

| Test | pihole1 (.11) | pihole2 (.21) | Result |
|------|---------------|---------------|--------|
| T1 Blocking (`doubleclick.net`) | 0.0.0.0 / :: | 0.0.0.0 / :: | ✅ Pass |
| T2 Normal lookup (`www.google.com`) | Real IPs | Real IPs | ✅ Pass |
| T3 Speed (NFR-2) | See below | See below | ✅ Pass (median) |
| T6 Logging | Laptop IP + Blocked | Laptop IP + Blocked | ✅ Pass |
| T7 Allowlist (on pihole1 only) | Real IP returned | Still blocked (expected) | ✅ Pass |

## T3 — Speed (NFR-2: cached < 40 ms, uncached < 110 ms)
Method: warm-up query first; 3 domains per server not recently looked up; each timed twice.

| Server | Domain | Uncached (ms) | Cached (ms) |
|---|---|---|---|
| pihole1 | reddit.com | 53.0 | 12.6 |
| pihole1 | debian.org | 29.3 | 3.7 |
| pihole1 | bbc.co.uk | 27.8 | 4.3 |
| pihole2 | archlinux.org | 54.7 | 42.9 ⚠️ |
| pihole2 | nasa.gov | 37.2 | 23.2 |
| pihole2 | mozilla.org | 32.7 | 8.8 |

- Medians — pihole1: uncached 29.3, cached 4.3. pihole2: uncached 37.2, cached ~16.
- archlinux.org cached re-test (5 samples): 
27.1996
5.2238
12.7459
5.4592
5.6501

## Lessons learned
1. **First measurement was wrong, not the server.** The first T3 run showed 509 ms uncached on
   pihole1. It included PowerShell loading `Resolve-DnsName` for the first time. After a warm-up
   query, pihole1's uncached lookups were 28–53 ms. → Check the measuring tool before blaming the system.
2. **One sample isn't data.** A single cached result (42.9 ms) exceeded the target while the rest were
   9–23 ms. → Use several samples and the median. NFR-2 method updated in requirements v1.2.
3. **Configuration drift (T7).** After allowlisting on pihole1 only, pihole2 still blocked the domain.
   Predicted correctly beforehand. → Always sync pihole1 → pihole2, and undo test changes (allowlist entry removed).
