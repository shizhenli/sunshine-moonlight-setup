---
title: "Moonlight Black Screen After Sleep: Fix Wake, Display, and Encoder"
description: "Diagnose a Moonlight black screen after Windows sleep: check host wake state, display topology, and Sunshine encoder logs, then repair and verify safely."
seo_title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder Fixes"
seo_description: "Diagnose a Moonlight black screen after Windows sleep: check host wake state, display topology, and Sunshine encoder logs, then repair and verify safely."
keywords:
  - "moonlight black screen after sleep"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

A Moonlight stream that goes black after the host PC sleeps is usually not a Moonlight bug. In most cases the host woke, but the display topology changed, the GPU session was lost, or Sunshine is still holding an encoder that no longer has a valid capture surface. The client shows a connected session with no video, or a spinner that never resolves.

This guide treats **moonlight black screen after sleep** as three separate failures: wake, display, and encoder. You will isolate which one you have, apply the smallest fix that works, and keep a rollback path.

## Quick triage: which layer is failing

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Client connects, audio plays, video is black | Display topology changed on wake (monitor off, resolution or refresh changed) | Windows display settings and `sunshine.log` capture target |
| Client cannot reconnect at all after sleep | Host did not wake, or NIC dropped and did not re-register | Host power state, Wake-on-LAN, and ping from the client |
| Stream starts, then freezes to black within seconds | Encoder session lost on GPU reset or driver reinit | `sunshine.log` encoder lines and Windows Event Viewer GPU events |
| Black screen only on a second monitor or TV | Capture target points at a display that is asleep or disconnected | Sunshine display selection and `display_device` settings |
| Works after a manual reboot, fails after every sleep | Power management disabling the display adapter or USB/network device | Device Manager power management tabs |

## Reproduce the failure and capture evidence

Do not change settings until you can reproduce the fault on demand. A reproducible failure is what makes the log evidence usable.

1. Start a stream from Moonlight and confirm video works.
2. Disconnect the client, then put the host to sleep from the Start menu (not by closing the lid, unless that is your normal path).
3. Wake the host the way you normally do, either locally or over the network.
4. Reconnect from Moonlight and note the exact time the black screen appears.

Then collect the Sunshine log. On Windows the default install writes to:

```text
C:\Program Files\Sunshine\config\sunshine.log
```

If you run Sunshine as a service or from a portable folder, the log sits next to the executable or under `%LOCALAPPDATA%\Sunshine\`. Pull the last session with timestamps:

```powershell
# Show the tail of the Sunshine log with timestamps
Get-Content "C:\Program Files\Sunshine\config\sunshine.log" -Tail 200

# Filter for encoder and display events around the failure
Select-String -Path "C:\Program Files\Sunshine\config\sunshine.log" -Pattern "encoder|display|dxgi|nvfbc|amf|vaapi|error|warn"
```

Also record the display state at the moment of failure. Run this on the host while the black stream is active:

```powershell
# Current displays, resolutions, and active state
Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorBasicDisplayParams |
  Select-Object InstanceName, Active

# GPU and driver events in the last 30 minutes
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddMinutes(-30)} |
  Where-Object { $_.ProviderName -match 'Display|nvlddmkm|amdkmdag|igfx' } |
  Select-Object TimeCreated, ProviderName, Id, Message
```

What to look for in the log: an encoder initialization line immediately followed by a capture failure, a display change event between stream start and the black frame, or a reconnect that never reaches encoder setup. If the log shows the client connecting and the encoder starting cleanly, your problem is downstream of Sunshine, usually the display or the client decode path.

If the host never appears in Moonlight after wake, stop here and work through [Sunshine Moonlight Not Connecting: Fix the Host Discovery Step](/guides/sunshine-moonlight-setup-sunshine-moonlight-not-connecting-1794652268-2/) before touching encoder settings. If the host is listed but pairing or discovery is inconsistent, see [Sunshine Host Not Found: Fix Moonlight Discovery Before Pairing](/guides/sunshine-moonlight-setup-sunshine-host-not-found-1794652275-4/).

## Fix the wake layer first

A host that is technically awake but has not re-established its network or GPU session will always produce a black stream. Check these in order.

- Confirm the host actually woke. Ping it from the client and check the system uptime and last wake time in Event Viewer under System, source `Power-Troubleshooter`.
- If Wake-on-LAN is your wake method, verify the adapter still has WoL enabled after driver updates. A NIC that drops its magic-packet registration after sleep will leave Moonlight showing a stale host entry.
- Disable "Allow the computer to turn off this device to save power" on the network adapter and on the display adapter in Device Manager. This is the single most common cause of a host that wakes but cannot stream.
- If you use a USB or Bluetooth controller, confirm it re-enumerates after wake. Input failures are covered separately in [Moonlight Controller Not Working in Stream: Fix Input Delivery](/guides/sunshine-moonlight-setup-moonlight-controller-not-working-1794652271-3/).

## Fix the display layer

Windows changes display topology on wake more often than people expect. A monitor that powers down, a TV that switches input, or a laptop lid closing can all remove the display Sunshine was capturing.

1. Open Sunshine's web UI, usually at `https://localhost:47990`, and check the display and output settings. If a specific display is selected and that display is asleep, capture returns black frames.
2. In Windows Settings, under System and Display, confirm the resolution and refresh rate match what you configured in Sunshine. A refresh change after wake can invalidate the capture surface.
3. If you stream to a TV that sleeps independently, either keep the display awake during streaming or configure Sunshine to capture a virtual display rather than a physical one.
4. For multi-monitor hosts, disconnect unused displays before testing. This removes one variable and often makes the failure disappear, which confirms the diagnosis.

After any display change, restart the Sunshine service so it re-enumerates capture targets. Do not rely on a reconnect alone.

## Fix the encoder layer

If the log shows encoder errors after wake, the GPU session was lost. Common triggers are driver power management, a GPU reset during sleep, and encoder sessions that were never released.

- Update or roll back the GPU driver. A driver update that changed sleep behavior is a frequent cause; rolling back to the previous version is a legitimate fix.
- In Sunshine's web UI, switch the encoder temporarily to a different backend (for example from NVENC to a software or alternative hardware encoder) and retest. If the black screen disappears, the problem is the hardware encoder path, not Moonlight.
- Reduce the stream resolution and bitrate to a conservative value for one test. If a lower setting works, the failure is encoder resource exhaustion rather than a sleep-specific bug.
- Check for a stuck Sunshine process. Kill it from Task Manager, confirm no `sunshine.exe` remains, then start it again. A process that survived sleep with a dead encoder handle will keep serving black frames.

## Verification pass condition

A repair is only confirmed when all of the following hold in one continuous test:

1. Stream video and audio from the host to the client.
2. Put the host to sleep and wake it using your normal method.
3. Reconnect from Moonlight without restarting Sunshine or rebooting Windows.
4. Video appears within a few seconds, audio is in sync, and the stream survives at least two minutes without freezing.

Repeat the sleep and wake cycle three times. A fix that works once but fails on the second cycle is not fixed.

## Backup and rollback

Before changing encoder settings, display configuration, or drivers, save the current state.

```powershell
# Back up Sunshine configuration
Copy-Item "C:\Program Files\Sunshine\config" "C:\SunshineBackup\config-$(Get-Date -Format yyyyMMdd-HHmm)" -Recurse
```

Record the current GPU driver version from Device Manager so you can reinstall it if an update makes things worse. If a change breaks streaming entirely, restore the config folder, restart the Sunshine service, and revert the driver. Keep one change per test cycle so you always know what caused the regression.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## FAQ

### Why does Moonlight show a black screen only after the host sleeps, not after a reboot?

Sleep preserves the running session, so Sunshine keeps its encoder and capture handles across the suspend. On wake, those handles can point at a display or GPU context that no longer exists. A reboot rebuilds everything from scratch, which is why the same configuration works after restart but fails after sleep.

### Does disabling sleep on the host fix the black screen permanently?

It removes the trigger, not the cause. Disabling sleep is a valid workaround for a dedicated streaming host, but if you need sleep for power reasons, fix the display and encoder layers instead. Otherwise the same failure will return after a driver update or a monitor change.

### Should I change settings in Moonlight or in Sunshine?

The black screen after wake is almost always a host-side problem. Moonlight is only decoding what it receives. Change Sunshine's display and encoder settings first, and only adjust Moonlight's decoder or bitrate if the host log shows a clean encode with no video arriving.

### Can a virtual display solve the black screen after sleep?

Often yes. A virtual display does not power down with a physical monitor, so the capture target stays valid across sleep. It adds configuration complexity, and it is worth testing only after you have confirmed the display layer is the failing one.

If you have worked through wake, display, and encoder and the failure persists across driver versions and clean configs, the environment likely has a deeper interaction between power management and capture. The [diagnostic kit](/diagnostic-kit/) covers log collection for those setups, and you can [book a short consult](/#consult) if you want a second pair of eyes on the evidence.
