---
title: "Moonlight Controller Not Working in Stream? Fix Input Delivery"
description: "Diagnose why Moonlight ignores your controller mid-stream: check client input mode, Sunshine input permissions, and Windows device state, then verify."
seo_title: "Moonlight Controller Not Working: Fix Stream Input Delivery"
seo_description: "Diagnose why Moonlight ignores your controller mid-stream: check client input mode, Sunshine input permissions, and Windows device state, then verify."
keywords:
  - "moonlight controller not working"
date: "2026-11-14T19:41:26+08:00"
publishDate: "2026-11-14T19:41:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

A controller that works in the Moonlight menu but does nothing once the stream starts is almost always an input-delivery problem, not a pairing problem. The client is connected and video is flowing, but the gamepad events are either captured by the wrong window, blocked by a permission layer, or never forwarded to the host. The most common root cause is Moonlight's input mode being set to touch or disabled instead of gamepad, followed by Sunshine running without the input permission it needs on Windows.

This guide walks through triage, reproduction, repair, and verification for **moonlight controller not working** during an active stream, with paths for both the Moonlight client and the Sunshine host.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Controller works in Moonlight menu, dead in game | Client input mode set to touch/disabled, or game window not focused | Moonlight Settings > Input > Input mode; click inside the game window |
| No controller detected at all on client | Bluetooth/USB pairing dropped, or Android/iOS permission revoked | OS Bluetooth settings and Moonlight app permissions |
| Controller works on host locally, not over stream | Sunshine input permission missing or ViGEmBus not installed | Sunshine log for `ViGEm` and input errors |
| Input works, then stops after a few minutes | USB selective suspend or Bluetooth power saving | Windows Device Manager power settings |
| Buttons map wrong or stick drifts | Stale controller profile or duplicate virtual device | Windows Game Controllers list; Sunshine input config |
| Only one player works in co-op | Multiple controllers not enumerated before stream start | Connect all pads, then restart the stream |

## Reproduce the fault before changing anything

Start a stream and confirm exactly where input dies. This separates a client-side capture issue from a host-side injection issue.

1. Connect the controller to the client device and open Moonlight. Move through the app menu with the pad. If the menu responds, the client sees the device.
2. Start the stream. Press the Moonlight overlay shortcut (default `Ctrl+Alt+Shift+X` on desktop clients) and check whether the overlay responds to the pad.
3. If the overlay responds but the game does not, the game window is not focused or is running as administrator while Moonlight is not.
4. If nothing responds, check the client input mode in Moonlight Settings > Input. Set it to Gamepad (or Auto) rather than Touch or Disabled.
5. On the host, open Windows Game Controllers (`joy.cpl`) while the stream is running. A Sunshine virtual gamepad should appear when a client controller is active.

On the host, tail the Sunshine log to see whether input devices are being created. The default location on Windows is:

```powershell
# Sunshine log (Windows, installed build)
Get-Content "$env:ProgramFiles\Sunshine\config\sunshine.log" -Tail 80 -Wait

# Look for input-related lines
Select-String -Path "$env:ProgramFiles\Sunshine\config\sunshine.log" -Pattern "ViGEm|input|gamepad|permission"
```

On Linux hosts, the log is typically under `~/.config/sunshine/sunshine.log`. On a Steam Deck or Linux client, check the Moonlight Flatpak log with `journalctl --user -u app-org.moonlight_stream.Moonlight` if the pad is not detected.

If the log shows ViGEmBus errors or permission denials, the problem is on the host. If the log shows no input activity at all while you press buttons, the client is not forwarding events. For discovery-level failures where the stream never starts, see [Sunshine Moonlight Not Connecting: Fix the Host Discovery Step](/guides/sunshine-moonlight-setup-sunshine-moonlight-not-connecting-1794652268-2/).

## Repair steps, verification, and rollback

Work from the client outward. Change one layer at a time so you can tell which fix worked.

**Client side.** In Moonlight Settings > Input, set Input mode to Gamepad. On Android, grant the app the Physical activity and Bluetooth permissions under Android Settings > Apps > Moonlight > Permissions. On iOS, confirm the controller appears in Settings > Bluetooth and that Moonlight has local network access. Reconnect the pad, then restart the stream.

**Host side.** Confirm Sunshine is running with the input permission it needs. On Windows, install or repair ViGEmBus from the Sunshine installer if `joy.cpl` never shows a virtual pad. Run Sunshine and the game at the same privilege level; a non-elevated Moonlight session cannot inject input into an elevated game. On Linux, ensure the Sunshine service user is in the `input` group and that `uinput` is available.

**Power and device state.** In Device Manager, open the controller and each USB root hub, then clear "Allow the computer to turn off this device to save power" under Power Management. For Bluetooth pads, disable Bluetooth power saving in the adapter's properties.

**Verification pass condition.** With the stream running and the game window focused, open `joy.cpl` on the host and confirm a virtual gamepad appears and its axes move when you press the stick. Then confirm the in-game control test or menu responds. Input is fixed only when both the host device list and the game respond; a responding overlay alone is not sufficient.

**Backup and rollback.** Before editing Sunshine config, copy `sunshine.conf` and the `apps.json` file from the Sunshine config directory to a dated backup folder. If a change makes things worse, stop the Sunshine service, restore both files, restart the service, and reconnect. For client-side changes, note the previous Input mode so you can revert it in one step.

If the host is never discovered at all, work through [Sunshine Host Not Found: Fix Moonlight Discovery Before Pairing](/guides/sunshine-moonlight-setup-sunshine-host-not-found-1794652275-4/) before returning to input troubleshooting. If the stream starts but the display stays dark, see [Moonlight Black Screen After Sleep: Wake, Display, Encoder](/guides/sunshine-moonlight-setup/) for the display and encoder path.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## FAQ

### Why does my controller work in the Moonlight menu but not in the game?

The client is capturing the pad, but the game window is not receiving the injected events. Focus the game window, match privilege levels between Moonlight and the game, and confirm the client Input mode is set to Gamepad rather than Touch.

### Does Sunshine need ViGEmBus for controller input?

On Windows, yes for virtual gamepad injection. If `joy.cpl` never lists a virtual pad during a stream, reinstall or repair ViGEmBus through the Sunshine installer and restart the Sunshine service.

### Why does my controller stop working after a few minutes of streaming?

USB selective suspend or Bluetooth power saving is usually cutting the device. Disable power management on the controller and USB root hubs in Device Manager, then reconnect and retest.

### Can I use multiple controllers in one Moonlight stream?

Yes, but connect and enumerate all pads before starting the stream. Controllers added mid-stream may not be picked up until you restart the session.

## When the environment is more complex

If you are running Sunshine behind a VPN, on a virtualized host, or across multiple network segments, input and discovery faults can overlap. The [diagnostic kit](/diagnostic-kit/) covers log collection and network checks for those setups. If you would rather have the configuration reviewed directly, you can [book a consultation](/#consult) and bring your Sunshine log and client details.
