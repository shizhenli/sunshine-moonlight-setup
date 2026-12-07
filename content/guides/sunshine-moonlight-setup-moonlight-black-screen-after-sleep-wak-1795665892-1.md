---
title: "Moonlight Black Screen After Sleep: Wake Path, Display State, and Encoder Check"
description: "Troubleshoot Moonlight black screen after sleep by checking wake path, display state, and encoder output on the Sunshine host. Step-by-step diagnosis with verification test."
seo_title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
seo_description: "Troubleshoot Moonlight black screen after sleep by checking wake path, display state, and encoder output on the Sunshine host. Step-by-step diagnosis with verification test."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-07T11:08:31+08:00
publishDate: 2026-12-07T11:08:31+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You connect after sleep and get a black frame instead of your desktop, so you are stuck before any controlled diagnosis. Here is how to isolate the cause.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check the wake path first
On the Sunshine host, confirm the machine actually woke from sleep. Press a key or move the mouse, then check the power LED and any monitor. If the host is still asleep, Moonlight may connect to a stale session that sends black frames. Result: if the host does not wake on input, fix the sleep settings or wake-on-LAN before touching Moonlight.

## Verify the display state
After waking, the host may have no active display because the monitor is off or the GPU dropped the output. On Windows, open Settings > System > Display and confirm a display is detected. On Linux, run `xrandr` and check for a connected output with a resolution. Result: if no display is listed, the host is encoding an empty frame. Reconnect the monitor or force a virtual display, then retry the stream.

## Inspect the encoder output
In Sunshine, open the web UI and check the encoder status. Look for errors such as "no encoder" or a resolution of 0x0. If the encoder shows inactive after sleep, restart the Sunshine service. Result: a healthy encoder shows an active session with a valid resolution. This is the **Moonlight Black Screen After Sleep: Wake, Display, Encoder** check that separates a host frame problem from a client problem.

## Verification test
Stop the stream, restart Sunshine, wake the host, and reconnect. You should see the desktop within a few seconds. If the frame is still black, note whether the host display and encoder status changed after wake.

## Rollback and recovery
If changes make things worse, revert to your previous display or sleep settings and restart the host. For guided help, [ask for help](/#consult).
