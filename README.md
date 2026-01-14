# IT Support / Help Desk Portfolio — Runbooks, Tickets, and Entra ID Lab Evidence

## Overview
This repository contains:
- **Help desk runbooks** (standard troubleshooting procedures)
- **Sample tickets** (realistic incident write-ups aligned to the runbooks)
- **Microsoft Entra ID (Azure AD) lab evidence** (redacted screenshots)

Everything is written to be **recruiter-friendly**, **consistent**, and **safe to share publicly** (no sensitive identifiers).

---

## What skills this shows

### Help Desk / IT Support
- Structured troubleshooting using runbooks (network, Wi-Fi quality, printing)
- Clear ticket documentation (impact, environment, steps, resolution, next steps)
- Basic Windows networking checks (ipconfig, ping, flushdns, winsock reset)
- Knowing when to escalate (multi-user impact, DHCP/DNS outage indicators)

### Microsoft Entra ID (Azure AD) fundamentals (lab)
- Created users (Employee1, Help Desk users)
- Created a security group and managed membership
- Assigned the **Helpdesk Administrator** role
- Configured MFA/authentication method basics (Microsoft Authenticator)
- Used **Audit Logs** to verify admin actions (password reset, role/group actions)

---

## Repository map
- `RunBooks/`
  - `01_network_no_internet.md`
  - `02_intermittent_wifi.md`
  - `03-printer-offline.md`

- `Tickets/`
  - `Network Tickets/` (multiple scenarios that follow Runbook 01/02)
  - `Printer Tickets/` (printing scenarios that follow Runbook 03)
  - `README.md` (ticket index)

- `Screenshots-AD-Lab/`
  - Redacted screenshots from the Entra ID lab (see folder README if you add one)

---

## Privacy & redaction note (important)
This repo intentionally avoids sensitive information. Screenshots/logs are **redacted** to remove:
- Emails, phone numbers, user principal names (if real)
- Tenant IDs, object IDs, device IDs
- Temporary passwords, MFA secrets/QR codes/recovery codes
- Anything that could identify a real tenant/environment

---

## How to use this repo
1) Start with a runbook in `RunBooks/`.
2) Open related tickets in `Tickets/` to see how the same runbook becomes different real-world outcomes.
3) Review `Screenshots-AD-Lab/` for redacted Entra ID lab evidence.

---

## Disclaimer
This is a learning/practice repository. It does not contain real customer data or confidential production information.
