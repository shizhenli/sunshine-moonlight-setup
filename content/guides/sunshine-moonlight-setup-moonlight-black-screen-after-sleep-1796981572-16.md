---
title: "Moonlight Black Screen After Sleep: Reset the Host Capture Path"
description: "Fix Moonlight black screen after sleep by resetting the Sunshine host capture path, checking display wake state, and verifying with a short test stream."
seo_title: "Moonlight Black Screen After Sleep: Reset Host Capture"
seo_description: "Fix Moonlight black screen after sleep by resetting the Sunshine host capture path, checking display wake state, and verifying with a short test stream."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-17T11:08:35+08:00
publishDate: 2026-12-17T11:08:35+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You put the Sunshine host to sleep, woke it, and Moonlight reconnects, but the stream shows only a black frame while audio or input may still work. This is a host capture problem, not a client network problem, so diagnose the frame source before reconnecting again.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check the host display state first

On the Sunshine host, wake the physical display with a keypress or mouse movement, then confirm the monitor is actually on and not in standby. Open the Sunshine web UI and look at the current display or capture target. If it lists a disconnected or inactive monitor, that is your black frame source: Sunshine is capturing an output that is not producing pixels.

## Reset the capture path on the host

Stop the Sunshine service, wait five seconds, and start it again. Then re-select the active display in Sunshine's configuration and save. If the host uses a virtual display or dummy plug, confirm it is still enumerated after sleep; a missing virtual monitor will also yield a black frame. Do not change encoder settings yet, because the symptom follows the display, not the codec.

## Verification test

Reconnect from Moonlight and start a short stream. You should see the host desktop within a few seconds. Move the mouse and confirm the cursor appears in the stream. If the frame stays black while the host desktop is visible locally, the capture target is still wrong; return to the display selection step. This confirms whether the **moonlight black screen after sleep** is resolved at the host frame level.

## Rollback and recovery

If the new display selection makes things worse, restore the previous Sunshine display setting and restart the service again. Keep a note of the working target so you can switch back quickly after the next sleep cycle. For a guided check of your host configuration, [Ask for help](/#consult).
