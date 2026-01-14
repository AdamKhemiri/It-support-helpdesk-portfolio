# Runbook 01 — No Internet / No Network Connectivity

## Purpose
Restore connectivity for a user/device that cannot access the internet or internal resources.

## Scope
Windows 10/11 workstation on wired or Wi-Fi. Applies to single-user issues and basic triage for wider outages.

## Intake Questions (ask first)
1) Wired or Wi-Fi?  
2) One user or multiple users affected?  
3) What exactly fails: websites, VPN, shared drives, Teams/Outlook, all apps?  
4) Any error message (e.g., “No internet”, “DNS_PROBE_FINISHED”, “Limited connectivity”)?  
5) Did this start after a change (new router, Windows update, moving desks, VPN install)?

## Quick Triage
- **If multiple users are impacted:** treat as potential outage → check known outage channels/status page and escalate early.
- **If only one user/device:** proceed with device-level troubleshooting below.

## Step-by-Step Troubleshooting

### 1) Physical / basic checks (1–2 minutes)
**Wired**
- Confirm cable seated on both ends.
- Check link lights on PC dock/port and switch/router port.
- Try a different cable or port if available.

**Wi-Fi**
- Confirm Wi-Fi is ON and Airplane mode is OFF.
- Confirm connected to the correct SSID (not Guest).
- Check signal strength (weak signal can appear as “no internet”).

### 2) Confirm IP configuration (Windows)
1) Open **Command Prompt**.
2) Run:
   - `ipconfig /all`
3) Verify:
- Has an IPv4 address (not `169.254.x.x`).
- Has a default gateway.
- Has DNS servers.

**If IP is 169.254.x.x:** likely DHCP issue → go to Step 3.

### 3) Renew network + reset stack (common fix)
Run in Command Prompt (admin if possible):
- `ipconfig /release`
- `ipconfig /renew`
- `ipconfig /flushdns`

If still failing:
- `netsh winsock reset`
- `netsh int ip reset`
Reboot the PC afterward.

### 4) Connectivity tests (identify where it breaks)
Run these in order:

1) **Loopback**
- `ping 127.0.0.1`
  - If fails → local TCP/IP stack issue → Step 3 + reboot.

2) **Gateway**
- `ping <default-gateway-ip>`
  - If fails → local LAN/Wi-Fi issue (signal, cable, driver, switch port).

3) **Public IP (bypasses DNS)**
- `ping 8.8.8.8`
  - If fails → no route to internet (router/ISP/VPN/firewall).  
  - If works → internet path OK, likely DNS problem.

4) **DNS name**
- `ping google.com`
  - If fails but 8.8.8.8 works → DNS issue → Step 5.

### 5) Fix likely DNS issues
- Check DNS servers from `ipconfig /all`.
- Try switching to known DNS *only if allowed by policy* (otherwise escalate).
- Quick test:
  - `nslookup google.com`
- If DNS is assigned by DHCP, renew (`ipconfig /renew`) and reboot.

### 6) Driver / adapter checks
- Open **Device Manager → Network adapters**
- Look for:
  - Disabled adapter (enable it)
  - Warning icon (update/reinstall driver)
- If Wi-Fi: forget SSID and reconnect (re-enter credentials).

### 7) VPN and security software checks (safe/limited)
- If VPN is enabled, disconnect and retest.
- Confirm user is not connected to an “Always On” VPN profile that blocks local internet.
- If corporate security tooling is suspected of blocking traffic, escalate (do not disable security tools without approval).

## Resolution Criteria
Connectivity restored:
- User can reach internal resources (if applicable) and internet.
- Pings succeed for gateway and DNS name (or confirmed expected restrictions).

## Escalation Triggers
Escalate to Network/Systems when:
- Multiple users impacted.
- Gateway unreachable from multiple devices.
- DHCP appears down (many devices with 169.254.x.x).
- ISP/router outage suspected.
- Repeated failures after winsock/IP reset + reboot.

## Documentation (what to record)
- Symptoms + scope (single vs multiple users)
- IP/gateway/DNS observations
- Commands run + results (brief)
- What changed (if known)
- Final fix or escalation notes
