---
title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder — Step-by-Step Recovery"
description: "Troubleshoot Moonlight black screen after sleep by checking wake, display, and encoder settings on the Sunshine host. Follow exact steps to restore the stream."
seo_title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder — Step-by-Step Recovery"
seo_description: "Troubleshoot Moonlight black screen after sleep by checking wake, display, and encoder settings on the Sunshine host. Follow exact steps to restore the stream."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-19T09:09:16+08:00
publishDate: 2026-12-19T09:09:16+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake your Sunshine host from sleep, reconnect Moonlight, and get a black frame even though the stream connects.

## Check the Host Wake State

First, confirm the host actually woke. On the Sunshine machine, open a terminal and run `systemctl status sleep.target` (Linux) or check Event Viewer for power events (Windows). If the host is still in sleep or hybrid sleep, Moonlight will connect to a stalled encoder. Force a full wake by pressing a key on the host keyboard, then wait 10 seconds before reconnecting.

## Verify Display Output

A sleeping host often disables its display output. Check that the monitor or virtual display is active: run `xrandr` on Linux or check Display Settings on Windows. If the resolution shows as disabled or 0x0, the encoder has no frame to capture. Re-enable the display or set a fixed resolution, then restart the Sunshine service.

## Inspect Encoder Initialization

After sleep, the GPU encoder may fail to reinitialize. In Sunshine logs, look for lines containing "encoder" or "nvenc" or "vaapi". If you see "encoder not ready" or "failed to initialize", stop Sunshine, wait 5 seconds, and start it again. This forces a fresh encoder session.

## Verification Test

Reconnect Moonlight. If the black screen persists, try a different encoder (e.g., switch from NVENC to software) in Sunshine settings. A successful test shows the desktop within 3 seconds. If still black, note the exact log error.

## Rollback Note

If changes worsen the issue, revert to your previous Sunshine configuration backup and restart the service. This restores the last known working state.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

For guided diagnosis of this **Moonlight Black Screen After Sleep: Wake, Display, Encoder** failure, [Ask for help](/#consult).
