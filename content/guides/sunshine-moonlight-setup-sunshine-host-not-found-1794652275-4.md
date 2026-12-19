---
title: "Sunshine Host Not Found: Fix Moonlight Discovery Before Pairing"
description: "Trace why Moonlight cannot see your Sunshine host: check ports, firewall, mDNS, and logs, then verify discovery before pairing."
seo_title: "Sunshine Host Not Found: Diagnose Moonlight Discovery First"
seo_description: "Trace why Moonlight cannot see your Sunshine host: check ports, firewall, mDNS, and logs, then verify discovery before pairing."
keywords:
  - "sunshine host not found"
date: "2026-11-14T19:41:26+08:00"
publishDate: "2026-11-14T19:41:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

Moonlight shows **Sunshine host not found** or an empty host list even though Sunshine is running on the PC you want to stream from. In most cases the cause is not Sunshine itself but the discovery path: the client and host are on different subnets, a firewall rule is blocking UDP 47989 and 48010, or the mDNS broadcast never reaches the client. Fix discovery first, then pair.

## Quick triage: what the symptom tells you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Host list is completely empty on every client | mDNS/UDP 5353 blocked or client and host on different VLANs | Ping the host IP from the client; check router client isolation |
| Host appears, then disappears after a minute | Sunshine service restarting or port conflict | `sunshine.log` for bind errors; check for a second Sunshine instance |
| Host never appears but manual IP entry works | Broadcast discovery blocked, unicast fine | Add the host by IP in Moonlight and confirm pairing screen loads |
| Host appears on one device only | Per-device firewall profile or Wi-Fi AP isolation | Compare Windows network profile (Private vs Public) on the host |
| "Host not found" only after sleep or reboot | Network adapter not ready when Sunshine starts | Check Sunshine service start type and adapter wake settings |

## Reproduce the failure before changing anything

Confirm the host is actually reachable and Sunshine is listening. On the Sunshine host (Windows), open PowerShell as administrator:

```powershell
# Confirm Sunshine process and listening ports
Get-Process sunshine -ErrorAction SilentlyContinue
netstat -ano | findstr "47989 47990 48010 5353"

# Confirm the Windows firewall allows Sunshine
Get-NetFirewallRule -DisplayName "*Sunshine*" | Select-Object DisplayName,Enabled,Direction,Profile

# Confirm the host IP and network profile
Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.PrefixOrigin -ne 'WellKnown'}
Get-NetConnectionProfile
```

On the Moonlight client, note the host IP from the output above and try adding it manually (Add PC > Enter IP address). If manual entry reaches the PIN screen, discovery broadcast is the problem, not Sunshine. If manual entry also fails, the port or firewall is the problem.

Check the Sunshine log for bind and discovery errors. On Windows the log is at `C:\Program Files\Sunshine\config\sunshine.log`; on Linux it is usually `~/.config/sunshine/sunshine.log`. Look for lines containing `bind`, `failed`, or `mDNS`:

```bash
grep -iE "bind|failed|mdns|47989|48010" ~/.config/sunshine/sunshine.log | tail -n 40
```

If Sunshine reports a bind failure on 47989 or 48010, another process is holding the port. Stop the conflicting process or change the Sunshine port in `sunshine.conf` (for example `port = 47990`) and restart the service.

## Repair steps that keep the change reversible

1. **Set the host network profile to Private.** A Public profile silently blocks inbound Sunshine traffic. In Windows Settings > Network & Internet > Ethernet or Wi-Fi, switch the profile to Private.
2. **Allow Sunshine through the firewall on all profiles.** Add inbound rules for TCP 47984, 47989, 47990 and UDP 47998-48010, scoped to your local subnet rather than Any.
3. **Keep client and host on the same subnet.** If they are on different VLANs, enable mDNS reflection on the router or add the host manually by IP in Moonlight.
4. **Restart Sunshine after config changes.** Use `Restart-Service sunshine` on Windows or `systemctl --user restart sunshine` on Linux.
5. **Re-test discovery.** Open Moonlight, wait up to 30 seconds for the host to appear, then confirm the PIN screen loads.

Before editing `sunshine.conf` or firewall rules, export a backup so you can roll back:

```powershell
Copy-Item "C:\Program Files\Sunshine\config\sunshine.conf" "C:\Program Files\Sunshine\config\sunshine.conf.bak"
Get-NetFirewallRule -DisplayName "*Sunshine*" | Export-Clixml "$env:USERPROFILE\sunshine-firewall-backup.xml"
```

To roll back, restore the `.bak` file, re-import the firewall rules with `Import-Clixml`, and restart the service. If the host still does not appear, the problem may be deeper than discovery; see the [Sunshine Moonlight not connecting guide](/guides/sunshine-moonlight-setup-sunshine-moonlight-not-connecting-1794652268-2/) for the full connection chain.

## Verification pass condition

Discovery is fixed when Moonlight lists the host within 30 seconds on a fresh client launch, manual IP entry reaches the PIN screen, and `sunshine.log` shows no bind or mDNS errors after a service restart. If the host appears but the stream fails, move to the [Moonlight black screen after sleep guide](/guides/sunshine-moonlight-setup/) or the [Moonlight controller not working guide](/guides/sunshine-moonlight-setup-moonlight-controller-not-working-1794652271-3/) depending on the symptom.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## FAQ

### Why does Moonlight find the host on my phone but not my PC?

Per-device firewall profiles and Wi-Fi AP isolation are the usual causes. Check that the PC client is on the same subnet and that the host's firewall rule allows that device's IP range.

### Can I skip discovery and connect by IP?

Yes. Add the host manually in Moonlight using its LAN IP. This bypasses mDNS and is the fastest way to confirm whether discovery or the connection itself is broken.

### Does Sunshine need a static IP?

A DHCP reservation is enough. If the host IP changes, manual entries in Moonlight break and discovery may appear intermittent.

### Why does the host vanish after a reboot?

Sunshine may start before the network adapter is ready. Set the service to Automatic (Delayed Start) and confirm the adapter is not set to power off to save energy.

For complex multi-VLAN or VPN setups, the [diagnostic kit](/diagnostic-kit/) covers packet capture and mDNS reflection checks. If you want a second pair of eyes on your configuration, [book a consultation](/#consult).
