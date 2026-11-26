# Ticket 06 — Persistent connectivity issues (winsock reset)

## Issue Summary
User has intermittent connectivity/DNS issues that persist after standard flush/renew and reboots.

## User Impact
- Affected user(s): 1 user
- Business impact: Unstable access to web/apps; frequent interruptions
- Severity: Medium

## Environment
- Device: Windows 11 laptop
- Connection: Wi-Fi
- Location: Office/Remote
- Related systems: Windows network stack

## Troubleshooting Steps (chronological)
1) Confirmed scope: device-specific; network works for other users.
2) Verified Wi-Fi connection and rebooted device.
3) Ran standard fixes:
   - `ipconfig /flushdns`
   - `ipconfig /release` + `ipconfig /renew`
   → No lasting improvement
4) Executed network stack reset:
   - `netsh winsock reset`
   - (Optional per procedure) `netsh int ip reset`
5) Rebooted PC and retested browsing/connectivity.

## Root Cause (if known)
Suspected Windows network stack issue (improved after winsock reset).

## Resolution
Winsock reset and reboot restored stable connectivity.

## Result / Verification
User maintained stable internet connection; web/apps working normally.

## Prevention / Next Steps
If it returns:
- Update/reinstall network adapter drivers
- Check VPN/security software conflicts and escalate if needed

## Related Runbook
- [Network connectivity runbook](../../RunBooks/01_network_no_internet.md)
