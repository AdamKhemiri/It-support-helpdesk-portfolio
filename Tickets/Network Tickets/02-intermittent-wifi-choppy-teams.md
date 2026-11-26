# Ticket 02 — Intermittent Wi-Fi causing choppy Teams calls

## Issue Summary
User reports choppy Teams audio/video, occasional Wi-Fi disconnects, and intermittent slow browsing.

## User Impact
- Affected user(s): 1 user
- Business impact: Meetings disrupted
- Severity: Medium

## Environment
- Device: Windows 11 laptop
- Connection: Wi-Fi
- Location: Office
- Related systems: Wi-Fi/AP coverage, VPN (tested)

## Troubleshooting Steps (chronological)
1) Confirmed scope: user-specific (others nearby not reporting same issue).
2) Checked signal strength: user was far from Wi-Fi source/AP (possible weak signal).
3) Disconnected/reconnected Wi-Fi; verified correct SSID.
4) Band check:
   - Preferred 5 GHz for calls when signal is strong.
   - If available, switched to the SSID/band with the stronger signal.
5) Restarted Wi-Fi adapter (disable/enable in Windows).
6) Tested VPN impact (per policy):
   - Temporarily disconnected VPN and retested call quality.
7) Verified improvement after band/signal adjustment + reconnect.

## Root Cause (if known)
Likely weak Wi-Fi signal / coverage causing instability and real-time call degradation.

## Resolution
Stabilized connection by improving Wi-Fi conditions (reconnect + adapter reset + band/signal adjustment). VPN impact tested and documented.

## Result / Verification
User completed a 10–15 minute Teams call without audio drops.

## Prevention / Next Steps
- Recommend sitting closer to the AP or a stronger coverage area for calls.
- If multiple users report the same area issue, escalate for AP placement/channel review.

## Related Runbook
- [Intermittent Wi-Fi runbook](../../RunBooks/02_intermittent_wifi.md)
