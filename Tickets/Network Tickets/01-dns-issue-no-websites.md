# Ticket 01 — Websites won’t load (DNS resolution issue)

## Issue Summary
User is connected to Wi-Fi, but websites won’t load and internet-dependent apps fail.

## User Impact
- Affected user(s): 1 user
- Business impact: Cannot access web/email/web apps
- Severity: Medium

## Environment
- Device: Windows 11 laptop
- Connection: Wi-Fi
- Location: Office
- Related systems: DNS / Internet access

## Troubleshooting Steps (chronological)
1) Confirmed scope: only this device affected.
2) Verified Wi-Fi connected to correct SSID; Airplane mode off.
3) Checked IP configuration:
   - `ipconfig /all` showed valid IPv4 and default gateway.
4) Ping tests:
   - `ping <default-gateway>` = success
   - `ping 8.8.8.8` = success
   - `ping google.com` = failed (name resolution)
5) Cleared DNS cache:
   - `ipconfig /flushdns`
6) Renewed DHCP lease:
   - `ipconfig /release`
   - `ipconfig /renew`
7) Retested browsing and `ping google.com` = success.

## Root Cause (if known)
Client DNS resolution issue (DNS cache/temporary DNS failure). Confirmed because IP ping worked but hostname ping failed until flush/renew.

## Resolution
Flushed DNS and renewed IP lease.

## Result / Verification
User confirmed websites load and internet-dependent apps function normally.

## Prevention / Next Steps
If recurring:
- Verify DNS server settings/policy
- Check whether VPN or security tooling is affecting DNS resolution

## Related Runbook
- [Network connectivity runbook](../../RunBooks/01_network_no_internet.md)
