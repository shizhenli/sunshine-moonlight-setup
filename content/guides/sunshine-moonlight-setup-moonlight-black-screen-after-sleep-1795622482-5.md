---
title: "Moonlight Black Screen After Sleep: Is the Host Sending a Frame?"
description: "Fix Moonlight black screen after sleep by checking whether Sunshine's host is sending a valid frame, then verify with a controlled reconnect test."
seo_title: "Moonlight Black Screen After Sleep: Is the Host Sending a Frame?"
seo_description: "Fix Moonlight black screen after sleep by checking whether Sunshine's host is sending a valid frame, then verify with a controlled reconnect test."
keywords:
  - "moonlight black screen after sleep"
date: 2026-11-28T21:52:57+08:00
publishDate: 2026-11-28T21:52:57+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You connect to your Sunshine host after it wakes from sleep, but Moonlight shows only a black frame instead of your desktop. This is a common **moonlight black screen after sleep** symptom, and it usually means the host is awake but not delivering a usable frame to the encoder.

## Check the host display state

On the Sunshine host, open a local terminal or remote session and run `xrandr` (Linux) or check Display settings (Windows). Confirm the primary display is active and not set to a sleep or disconnected state. If the display shows as off or has no mode, the host has no frame to send. Wake the display with a local keyboard or mouse input, then confirm the resolution matches what Moonlight expects.

## Check the encoder and stream log

Open the Sunshine web UI and review the last stream log. Look for encoder initialization errors or messages about no captured frame. If the log shows the encoder started but no frame was captured, the issue is display capture, not network. Restart the Sunshine service once, then reconnect.

## Verification test

Disconnect Moonlight fully, wait ten seconds, and reconnect. If the stream shows your desktop, the fix worked. If it stays black, note whether the Sunshine log now shows a captured frame; that tells you whether the problem moved to the client side.

## Rollback and recovery

If changes make things worse, revert the display mode or service restart to the previous state. Keep a local session open so you can recover without streaming.

If the black frame persists after these checks, [ask for help](/#consult) with your Sunshine log excerpt and display state.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
