---
title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder — A Step-by-Step Fix"
description: "Stream connects but shows a black frame after sleep? Follow these checks for wake, display, and encoder to restore your Moonlight stream."
seo_title: "Moonlight Black Screen After Sleep: Wake, Display, Encoder Fix"
seo_description: "Stream connects but shows a black frame after sleep? Follow these checks for wake, display, and encoder to restore your Moonlight stream."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-14T11:08:37+08:00
publishDate: 2026-12-14T11:08:37+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake your Sunshine host from sleep, reconnect with Moonlight, and get a black screen even though the stream connects. This is a common issue where the host sends a black frame after sleep, often due to the wake, display, or encoder state. Here’s a controlled diagnosis to fix it.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check 1: Wake State
First, verify the host actually woke from sleep. On the Sunshine host, open a terminal and run `systemctl status sleep.target` (Linux) or check Event Viewer for wake events (Windows). If the host is still in sleep or hybrid sleep, Moonlight may connect but receive no frame. Ensure the host is fully awake and responsive.

## Check 2: Display Output
Next, confirm the host’s display is active. If the monitor is off or the GPU output is disabled after sleep, Sunshine captures a black frame. Check that the monitor is on and the display is not in power-saving mode. On Windows, press Win+P and ensure “Extend” or “Duplicate” is selected. On Linux, run `xrandr` to verify the display is connected and active.

## Check 3: Encoder Initialization
After sleep, the encoder may fail to initialize. Restart the Sunshine service: `sudo systemctl restart sunshine` (Linux) or restart the Sunshine app (Windows). Then reconnect Moonlight. If the screen remains black, check Sunshine logs for encoder errors (e.g., “Failed to initialize encoder”). This often resolves the **Moonlight Black Screen After Sleep: Wake, Display, Encoder** issue.

## Verification Test
After these checks, reconnect Moonlight. You should see the host’s desktop. If still black, try a different encoder (e.g., switch from NVENC to software) in Sunshine settings, then restart the stream.

## Rollback/Recovery
If changes cause instability, revert to default encoder settings and restart Sunshine. For persistent problems, [Ask for help](/#consult).
