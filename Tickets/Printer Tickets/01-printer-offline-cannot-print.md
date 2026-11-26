# Ticket 01 — Printer Offline / Jobs Stuck in Queue

## Issue Summary
User reports network printer shows “Offline” and print jobs remain stuck in queue.

## User Impact
- Affected user(s): 1 user
- Business impact: Unable to print required documents
- Severity: Low to Medium

## Environment
- Device: Windows 11 desktop
- Printer type: Network printer
- Location: Office
- Related systems: Print Spooler / Printer queue

## Troubleshooting Steps (chronological)
1) Confirmed only one user affected; other users could print to the same printer.
2) Verified printer powered on with no visible error lights/messages.
3) Checked Windows printer settings:
   - Printer not paused
   - “Use Printer Offline” not enabled
4) Cleared print queue and restarted Print Spooler:
   - Cancelled stuck jobs
   - Restarted **Print Spooler** service via `services.msc`
5) Printed test page successfully.

## Root Cause (if known)
Local print queue/spooler state issue on the workstation (stuck jobs). Printer was operational for other users.

## Resolution
Cleared queue and restarted Print Spooler service.

## Result / Verification
User confirmed printing works and printer status shows Online.

## Prevention / Next Steps
- If recurring, reinstall approved driver or remove/re-add printer connection.
- If multiple users become affected, treat as printer/network issue and escalate.

## Related Runbook
- [Printer troubleshooting runbook](../../RunBooks/03-printer-offline.md)
