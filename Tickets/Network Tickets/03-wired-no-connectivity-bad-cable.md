# Ticket 03 — Wired connection down (faulty cable/port)

## Issue Summary
User has no network connectivity on Ethernet; cannot access internal resources or internet.

## User Impact
- Affected user(s): 1 user
- Business impact: User blocked from work
- Severity: High

## Environment
- Device: Desktop (Windows)
- Connection: Wired (Ethernet)
- Location: Office
- Related systems: Switch port / cabling

## Troubleshooting Steps (chronological)
1) Confirmed wired connection; checked link lights on NIC and switch.
2) Verified Ethernet cable seated correctly on both ends.
3) Tested with a known-good cable → link lights returned and connection restored.
4) Tried a different switch port to rule out a bad port.
5) Confirmed IP configuration:
   - `ipconfig` showed valid IPv4 and default gateway.
6) Ping tests:
   - `ping <default-gateway>` = success
   - `ping 8.8.8.8` = success

## Root Cause (if known)
Faulty Ethernet cable (confirmed by replacement restoring link/connectivity).

## Resolution
Replaced Ethernet cable (and validated port stability).

## Result / Verification
User regained network access; browsing and work apps functioning.

## Prevention / Next Steps
- Label/dispose bad cable.
- If the same port continues to fail, escalate to network team (possible port flapping).

## Related Runbook
- [Network connectivity runbook](../../RunBooks/01_network_no_internet.md)
