# Ticket 05 — Wi-Fi disconnects (adapter driver / power management)

## Issue Summary
User experiences recurring Wi-Fi disconnects; reconnecting temporarily helps but issue returns.

## User Impact
- Affected user(s): 1 user
- Business impact: Work interruptions due to frequent drops
- Severity: Medium

## Environment
- Device: Windows 11 laptop
- Connection: Wi-Fi
- Location: Office/Remote
- Related systems: Wi-Fi adapter driver, power settings

## Troubleshooting Steps (chronological)
1) Confirmed scope: isolated to this device (other devices stable on same Wi-Fi).
2) Verified correct SSID and acceptable signal strength.
3) Restarted Wi-Fi connection and rebooted laptop → issue returned.
4) Device Manager: reviewed adapter status and driver version.
5) Updated/reinstalled Wi-Fi adapter driver (approved version if applicable).
6) Reset interface: disabled/enabled Wi-Fi adapter.
7) Power Management: disabled “Allow the computer to turn off this device to save power” (if allowed).
8) Retested stability (browsing + short Teams test).

## Root Cause (if known)
Wi-Fi adapter driver/power saving behavior causing disconnects (likely; improved after driver + power setting change).

## Resolution
Updated/reinstalled Wi-Fi driver and adjusted power management to prevent sleep/disconnects.

## Result / Verification
Connection stable for 20+ minutes during testing; user reported no further drops during test window.

## Prevention / Next Steps
If it returns:
- Forget/re-add Wi-Fi profile
- Escalate for deeper WLAN/interference analysis

## Related Runbook
- [Intermittent Wi-Fi runbook](../../RunBooks/02_intermittent_wifi.md)
