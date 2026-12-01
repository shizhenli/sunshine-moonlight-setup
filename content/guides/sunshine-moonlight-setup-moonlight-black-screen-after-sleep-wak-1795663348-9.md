---
title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder – Step-by-Step Fix"
description: "Troubleshoot Moonlight black screen after sleep with a controlled diagnosis of wake, display, and encoder settings on Sunshine host."
seo_title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder – Step-by-Step Fix"
seo_description: "Troubleshoot Moonlight black screen after sleep with a controlled diagnosis of wake, display, and encoder settings on Sunshine host."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-01T11:08:31+08:00
publishDate: 2026-12-01T11:08:31+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You connect to your Sunshine host after it wakes from sleep, but Moonlight shows only a black frame. This guide walks you through a controlled diagnosis of the wake, display, and encoder stages to restore the expected stream.

## Check the host wake state

First, confirm the host is fully awake. Press a key or move the mouse on the host. If the display remains off, the host may be in a deeper sleep state. Check that your power settings allow wake on LAN or USB. A host that is not fully awake will send a black frame.

## Verify display output

On the host, ensure the monitor is active and not in power-saving mode. If you use a headless setup, a dummy plug or virtual display must be active. In Sunshine, open the web UI and check that the display is detected. If no display is listed, the black frame is expected. Reconnect the display or enable the virtual display.

## Inspect encoder settings

After sleep, the encoder may fail to initialize. In Sunshine, go to the encoder settings and switch to a different encoder (e.g., from NVENC to software). Apply and restart the stream. If the black frame persists, check the Sunshine logs for encoder errors. A common fix is to set the encoder to a software option temporarily.

## Verification test

With the host awake and display active, start a new Moonlight stream. If you see the desktop, the issue was wake or display. If still black, change the encoder and test again. This isolates the failing stage.

## Rollback and recovery

If changes worsen the issue, revert to your previous encoder settings and restart Sunshine. For persistent problems,

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult) to get personalized assistance.

By following these steps, you can resolve the **Moonlight Black Screen After Sleep: Wake, Display, Encoder** issue and restore your stream.
