# Ticket 04 — Network issues after Windows update (rollback/uninstall)

## Issue Summary
User reports connectivity issues beginning after a recent Windows Update (limited/no internet or unreliable connection).

## User Impact
- Affected user(s): 1 user
- Business impact: Unable to access required web/internal apps
- Severity: Medium to High

## Environment
- Device: Windows 11 laptop
- Connection: Wi-Fi
- Location: Office/Remote
- Related systems: Network adapter driver / Windows Update

## Troubleshooting Steps (chronological)
1) Confirmed timeline: issue started after Windows Update.
2) Verified basics: Wi-Fi enabled, correct SSID, Airplane mode off.
3) Checked IP configuration (`ipconfig`) and basic ping path (gateway / 8.8.8.8 / DNS name).
4) Attempted standard fixes:
   - `ipconfig /flushdns`
   - `ipconfig /release` + `ipconfig /renew`
   - Reboot
   → Issue persisted
5) Device Manager: checked network adapter; uninstalled/reinstalled adapter driver (then rebooted).
6) Per procedure/admin approval: uninstalled latest Windows quality update (Update History → Uninstall updates).
7) Rebooted and retested connectivity.

## Root Cause (if known)
Likely driver/stack conflict introduced by recent update (resolved after rollback/uninstall). Exact cause not confirmed.

## Resolution
Rolled back network adapter driver and removed the suspected Windows update (per procedure).

## Result / Verification
Connectivity restored; user confirmed normal browsing and app access.

## Prevention / Next Steps
- Pause updates temporarily if allowed; schedule update retry later.
- Document update KB/version if available for tracking/escalation.

## Related Runbook
- [Network connectivity runbook](../../RunBooks/01_network_no_internet.md)
