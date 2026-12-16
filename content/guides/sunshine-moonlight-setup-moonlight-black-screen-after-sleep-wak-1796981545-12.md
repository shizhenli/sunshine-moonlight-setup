---
title: "After Sleep, Black Frame: Isolate Wake, Display, or Encoder"
description: "Stream connects but shows a black frame after sleep. Follow these checks to isolate whether wake, display, or encoder is at fault and restore the stream."
seo_title: "Moonlight Black Screen After Sleep: Isolate Wake, Display, Encoder"
seo_description: "Stream connects but shows a black frame after sleep. Follow these checks to isolate whether wake, display, or encoder is at fault and restore the stream."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-16T09:09:12+08:00
publishDate: 2026-12-16T09:09:12+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake the host, reconnect Moonlight, and the stream connects but shows only a black frame. This is the **Moonlight Black Screen After Sleep: Wake, Display, Encoder** step, and you need to isolate which of the three is failing before changing settings.

## Check the host wake state

On the Sunshine host, open a terminal and run `systemctl status sleep.target` or check the power settings. If the host is still in sleep or suspend, the encoder has no active session. Confirm the host is fully awake by moving the mouse or pressing a key and watching the monitor. If the monitor stays dark, the wake step failed; adjust the host's sleep policy or wake it manually before reconnecting.

## Check the display output

With the host awake, verify that a monitor is connected and active. Run `xrandr` on Linux or check Display settings on Windows. If the output shows disconnected or the resolution is 0x0, the display is not initialized. Reconnect the monitor or set a persistent virtual display. Then reconnect Moonlight. A black frame with a valid display usually points to the encoder.

## Check the encoder

In Sunshine, open the log and look for encoder initialization errors after the last connection. If the log shows a failed encoder start, restart the Sunshine service. If the encoder starts but the frame stays black, switch the encoder temporarily (e.g., from hardware to software) to confirm.

## Verification test

After each change, disconnect and reconnect Moonlight. A successful test shows the desktop within five seconds. If the black frame persists, note which check failed and revert the last change before trying the next.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If you need a guided diagnosis, [Ask for help](/#consult).
