---
title: "Sunshine Moonlight Not Connecting: Fix the Host Discovery Step"
description: "Trace why Moonlight cannot find or reach your Sunshine host, with triage steps, log checks, safe config repairs, and a clear verification pass condition."
seo_title: "Sunshine Moonlight Not Connecting? Fix Host Discovery First"
seo_description: "Trace why Moonlight cannot find or reach your Sunshine host, with triage steps, log checks, safe config repairs, and a clear verification pass condition."
keywords:
  - "sunshine moonlight not connecting"
date: "2026-11-14T19:41:26+08:00"
publishDate: "2026-11-14T19:41:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

Moonlight shows no PC in its list, or the host appears and then fails to pair, even though Sunshine is running on the desktop. **Sunshine Moonlight not connecting** is most often a host discovery problem: the client and host are not on the same reachable network path, the Sunshine web UI is bound to the wrong interface, or a firewall is dropping the discovery and pairing traffic.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Moonlight list is empty on every device | Discovery blocked (UDP broadcast, VLAN, AP isolation) | Confirm client and host share one subnet and ping each other |
| Host appears, pairing code never accepted | Wrong PIN, stale pairing, or blocked TCP 47989 | Re-read the PIN in the Sunshine web UI and check firewall rules |
| Host appears then disappears after a minute | Sunshine service stopped or crashed | Check the Sunshine service state and the log tail |
| Works on one client, fails on another | Per-device firewall profile or client network | Compare the working client's subnet and adapter |
| Connects, then drops at stream start | Port range or encoder issue, not discovery | Verify UDP 47998-48010 and the encoder log lines |

## Reproduce the failure before changing anything

Write down what you actually see, because "not connecting" covers three different faults. Note the client device, its IP address, the host IP address, and the exact moment the failure happens: at list refresh, at PIN entry, or at stream launch.

On the Sunshine host, confirm the service is running and the web UI answers locally.

```bash
# Windows (PowerShell, run as administrator)
Get-Service Sunshine
Invoke-WebRequest http://127.0.0.1:47990 -UseBasicParsing | Select-Object StatusCode

# Linux
systemctl status sunshine
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:47990
```

A `200` from the local web UI means Sunshine is alive and the problem is network reachability, not the service. If the local request fails, fix the service first; discovery troubleshooting is pointless until the host answers on loopback.

Next, test from the client side. On a Windows client, open PowerShell; on Android or iOS, use any ping or network scanner app.

```bash
ping 192.168.1.50
Test-NetConnection 192.168.1.50 -Port 47989
Test-NetConnection 192.168.1.50 -Port 47984
```

Replace the address with your host's LAN IP. A failed ping points to subnet, VLAN, or AP isolation problems. A successful ping with a failed TCP 47989 test points to a firewall or a Sunshine binding issue.

## Read the Sunshine logs for the real error

Sunshine writes logs to a predictable location. Open the file and look at the last 50 lines around the time you pressed refresh in Moonlight.

- Windows: `C:\Program Files\Sunshine\config\sunshine.log`
- Linux: `~/.config/sunshine/sunshine.log`
- Docker: `docker logs <container-name> --tail 100`

```bash
tail -n 80 ~/.config/sunshine/sunshine.log | grep -iE "discovery|pair|bind|error|warn"
```

Useful signals: a `bind` failure means the configured address is not present on any adapter; repeated `pair` failures with a valid PIN usually mean the client is reaching a different host or a stale pairing entry exists; no log activity at all during a Moonlight refresh means discovery packets never arrive, which is a network or firewall fault.

Check the Sunshine web UI at `https://<host-ip>:47990` and open the Configuration tab. Confirm the address family and interface settings match your network. If the host has multiple adapters (VPN, Hyper-V, Docker, Wi-Fi plus Ethernet), Sunshine may be advertising on the wrong one.

## Safe repair steps and a verification pass condition

Back up the configuration before editing. Copy `sunshine.conf` and the `state` directory to a dated folder so you can restore in one step.

```bash
cp ~/.config/sunshine/sunshine.conf ~/.config/sunshine/sunshine.conf.bak
cp -r ~/.config/sunshine/state ~/.config/sunshine/state.bak
```

On Windows, copy `C:\Program Files\Sunshine\config\sunshine.conf` and the `state` folder to your Documents.

Apply fixes in this order, testing after each one:

1. Put the client and host on the same subnet. Disable AP isolation or guest-network separation on the router if the client is on Wi-Fi and the host is wired.
2. Allow Sunshine through the firewall on the correct profile. On Windows, check that the Private profile rule exists for TCP 47984, 47989, 48010 and UDP 47998-48010. On Linux, confirm `ufw` or `firewalld` permits those ports.
3. If the host has multiple adapters, set the bind address explicitly in `sunshine.conf` to the LAN IP you tested with ping, then restart the service.
4. Remove stale pairings in the Sunshine web UI under the PIN/Pairing section, then pair again with a fresh PIN.
5. If discovery still fails on a flat network, add the host manually in Moonlight by IP address to bypass broadcast discovery and confirm the rest of the path works.

Verification pass condition: from the client, the host appears in Moonlight's list within one refresh, pairing completes with a PIN shown in the Sunshine web UI, and a short test stream starts and stays connected for at least 60 seconds. If the host appears only after manual IP entry, discovery is still broken even though streaming works; treat that as a partial pass and continue with the network checks.

Rollback: stop Sunshine, restore `sunshine.conf.bak` over `sunshine.conf`, restore the `state` folder, and restart the service. This returns you to the last known configuration without touching your installed games or client pairings on other devices.

If the host is behind a VPN, a second router, or a virtualized network, the discovery path is more complex than a single subnet test can prove. The [diagnostic kit](/diagnostic-kit/) covers multi-adapter and routed setups, and you can [book a short consult](/#consult) if you want a second pair of eyes on the topology.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Related fixes for adjacent failures

If the host never appears at all, work through [Sunshine host not found: fix Moonlight discovery before pairing](/guides/sunshine-moonlight-setup-sunshine-host-not-found-1794652275-4/) for the discovery-specific checklist. If pairing succeeds but the stream starts black, see [Moonlight black screen after sleep: wake, display, encoder](/guides/sunshine-moonlight-setup/) for display and encoder causes. If the stream runs but input does nothing, use [Moonlight controller not working in stream: fix input delivery](/guides/sunshine-moonlight-setup-moonlight-controller-not-working-1794652271-3/).

## FAQ

### Why does Moonlight show my PC sometimes and not other times?

Intermittent discovery usually means the host is advertising on an adapter that changes state, such as a Wi-Fi adapter that sleeps or a VPN that connects and disconnects. Pin Sunshine to the stable LAN interface in `sunshine.conf` and disable adapter power saving on the host.

### Can I connect by IP address if discovery never works?

Yes. Adding the host manually in Moonlight with its LAN IP bypasses broadcast discovery. It confirms the pairing and streaming path works, but it does not fix discovery for other clients, so keep troubleshooting the network if you need automatic listing.

### Does Sunshine need the same subnet as Moonlight?

For automatic discovery, yes, broadcast traffic does not cross routers or VLANs by default. Manual IP entry can work across routed networks if the required TCP and UDP ports are forwarded and permitted, but that is a deliberate configuration, not a default.

### Which ports must be open for pairing and streaming?

Sunshine uses TCP 47984, 47989, and 48010, plus UDP 47998 through 48010. Discovery also relies on broadcast traffic on the local network. Open the TCP ports for pairing and the UDP range for streaming, and confirm the firewall rule applies to the network profile your client is on.
