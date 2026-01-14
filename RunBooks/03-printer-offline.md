# Runbook 03 — Printer Offline / Cannot Print

## Purpose
Restore printing when a user sees “Printer Offline”, jobs stuck in queue, or print failures.

## Scope
Windows 10/11 printing to a network printer or USB printer. Covers common queue/driver/connectivity checks.

## Intake Questions (ask first)
1) Is this a **network printer** or **USB/local** printer?  
2) One user affected or multiple users?  
3) What is the printer name/model (as shown in Windows)?  
4) Error message: “Offline”, “Driver unavailable”, “Paper jam” (even if printer looks fine)?  
5) Is the user able to print from other apps or only one app?

## Step-by-Step Troubleshooting

### 1) Quick checks (printer side)
- Ensure printer is powered on and awake (not sleep mode).
- Check for visible error lights/messages on the printer (paper/toner/jam).
- If network printer: confirm Ethernet cable is connected and link light is on.

### 2) Confirm Windows sees the printer correctly
1) Settings → Bluetooth & devices → Printers & scanners
2) Select the printer:
- Confirm it is not paused
- Confirm “Use Printer Offline” is not enabled

### 3) Clear the print queue (common fix)
- Open printer queue → cancel all jobs.
- Restart **Print Spooler** service:
  1) `services.msc`
  2) Find **Print Spooler**
  3) Restart

Then re-test printing.

### 4) Verify connectivity (network printers)
- If printer IP is known (or can be found on printer display/config page):
  - `ping <printer-ip>`
- If ping fails:
  - Check user network connectivity (use Runbook 01 basics).
  - If multiple users can’t reach printer → escalate to Network/Printer support.

### 5) Remove and re-add printer (if allowed)
- Remove the printer from Windows.
- Re-add:
  - By printer name (shared printer) or by TCP/IP (printer IP).
- Print a test page.

### 6) Driver verification
Symptoms of driver issues:
- “Driver unavailable”
- Jobs stuck without printing
- Only one user affected while others can print

Actions:
- Install/update approved printer driver package.
- Reboot if required.
- Re-test.

## Resolution Criteria
- Printer status is Online
- Test page prints successfully
- User can print from at least one normal app (e.g., Notepad or PDF viewer)

## Escalation Triggers
Escalate when:
- Multiple users affected (printer likely down or network issue).
- Printer unreachable by ping from multiple devices.
- Hardware errors persist (paper path/maintenance errors).
- Driver package requires admin access or centralized deployment.

## Documentation (what to record)
- Printer name/model + network vs USB
- User scope (single vs multiple)
- Queue/spooler actions taken
- Ping/connectivity results (if network printer)
- Driver/re-add actions
- Final resolution or escalation notes
