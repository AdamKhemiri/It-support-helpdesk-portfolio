# Runbook 02 — Intermittent Wi-Fi / Choppy Calls

## Purpose
Stabilize Wi-Fi connectivity and improve real-time app performance (Teams/Zoom/VoIP), especially when connection drops or calls break up.

## Scope
Windows 10/11 on Wi-Fi. Focuses on user-impacting instability: packet loss, roaming, weak signal, congestion, or driver/power issues.

## Intake Questions (ask first)
1) Is the problem **only Wi-Fi** or also wired?  
2) What happens: disconnects, slow speeds, “reconnecting”, choppy audio/video?  
3) Where is the user located (office area/home)? Does it happen everywhere or only one spot?  
4) Time pattern: constant, peak hours, only during calls?  
5) Which SSID (Corp vs Guest)? 2.4 GHz vs 5 GHz (if known)?  
6) Any recent changes (new router/AP, Windows update, VPN changes)?

## Step-by-Step Troubleshooting

### 1) Confirm signal quality and basics
- Confirm connected to the correct SSID (not Guest).
- Check Wi-Fi signal strength:
  - If 1–2 bars or “weak”, move closer to AP or test another location.
- Turn Wi-Fi off/on, then reconnect.

### 2) Quick network stability test (packet loss)
Open Command Prompt:
- `ping 8.8.8.8 -n 30`

Interpretation:
- **0% loss** but still choppy → could be app/VPN/headset/CPU issue.
- **Any packet loss** or high spikes → Wi-Fi quality issue → proceed.

### 3) Check Wi-Fi band and interference (common fix)
- Prefer **5 GHz** for calls (more bandwidth, less interference) if coverage is strong.
- If user is far from AP and 5 GHz is weak, **2.4 GHz** may be more stable (slower but longer range).

If policy allows:
- Forget the Wi-Fi network and reconnect (forces a clean association).

### 4) Power management and adapter settings (Windows)
1) Device Manager → Network adapters → Wi-Fi adapter → Properties  
2) Power Management tab:
- Uncheck: “Allow the computer to turn off this device to save power” (if allowed by policy)

Also check:
- Windows Power Mode not set to extreme battery saving on laptops (if applicable).

### 5) Driver/OS checks
- Confirm latest approved Wi-Fi driver version (update if needed).
- Reboot after driver changes.

### 6) Verify VPN impact (if used)
- If the user is on VPN:
  - Disconnect VPN and test stability (if policy allows).
  - If stable off VPN but bad on VPN → escalate to Network/VPN team with findings.

### 7) Local congestion / AP roaming symptoms (office)
Clues:
- Worse in conference rooms or during busy hours
- Multiple users report same area issues

Actions:
- Capture location + time + SSID.
- Escalate with evidence (ping loss, affected area).

## Resolution Criteria
- No disconnects during a short test call.
- Ping test shows stable latency and no packet loss.
- User confirms call quality improvement.

## Escalation Triggers
Escalate when:
- Packet loss persists after band change + reconnect + power setting check.
- Multiple users affected in the same area.
- Suspected AP issue, channel congestion, or roaming misconfiguration.

## Documentation (what to record)
- Location/SSID/band (2.4 vs 5)
- Ping results (loss/latency)
- Steps taken (forget/reconnect, power setting, driver update)
- Whether VPN changes behavior
- Final fix or escalation details
