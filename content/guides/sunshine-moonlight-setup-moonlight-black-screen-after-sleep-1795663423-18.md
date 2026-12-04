---
title: "Moonlight Black Screen After Sleep: Verify the Host's Display Wake Before Reconnecting"
description: "Fix the Moonlight black screen after sleep by verifying the Sunshine host's display wake state before reconnecting, with exact checks and a rollback note."
seo_title: "Moonlight Black Screen After Sleep: Host Display Wake Check"
seo_description: "Fix the Moonlight black screen after sleep by verifying the Sunshine host's display wake state before reconnecting, with exact checks and a rollback note."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-04T09:08:57+08:00
publishDate: 2026-12-04T09:08:57+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake the Sunshine host, reconnect from Moonlight, and get a black frame instead of your desktop. This is a host display-wake problem, not a client problem, so work on the Sunshine machine first.

## Check the host display wake state

On the Sunshine host, after sleep, look at the physical monitor. Is it awake and showing the desktop, or still dark? If the monitor is dark, press a key or move the mouse and wait five seconds. If the desktop appears, the host display was asleep and the encoder captured a black frame. If the monitor stays dark, the display did not wake; check the monitor's input source and power state before continuing.

Next, open the Sunshine web UI on the host and confirm the stream is stopped. Then check the host's display settings: the active display must be the one Sunshine captures. If the host switched to a different display after sleep, the encoder may capture an inactive output.

## Reconnect and verify

Stop the Moonlight stream, wait ten seconds, and reconnect. If the frame is still black, wake the host display again and reconnect once more. A successful test shows the desktop within a few seconds of connecting. If the black frame returns only after sleep, the display wake is the cause.

## Rollback and recovery

If changes make things worse, revert the display settings to their previous values and restart the Sunshine service. Then reconnect to confirm the original behavior returns.

If the host display wakes but the frame stays black, the issue is past this step; capture the host display state and stream log, then

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult). This **moonlight black screen after sleep** check isolates the host frame before you change encoder settings.
