---
title: "Moonlight Black Screen After Sleep: The Host Frame Check That Restores Your Stream"
description: "Fix the Moonlight black screen after sleep by checking the host frame, verifying display output, and testing with a controlled reconnect. Practical steps for Sunshine hosts and Moonlight clients."
seo_title: "Moonlight Black Screen After Sleep: Host Frame Check & Fix"
seo_description: "Fix the Moonlight black screen after sleep by checking the host frame, verifying display output, and testing with a controlled reconnect. Practical steps for Sunshine hosts and Moonlight clients."
keywords:
  - "moonlight black screen after sleep"
date: 2026-11-29T09:06:50+08:00
lastmod: 2026-11-29T21:23:50+08:00
publishDate: 2026-11-29T09:06:50+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake your Sunshine host from sleep, reconnect Moonlight, and get a connected stream that shows only a black frame. This is a common **moonlight black screen after sleep** issue, and it usually means the host is sending a blank frame rather than a failed connection. Before changing settings, confirm what the host is actually sending.

## Check the host display state

On the Sunshine host, look at the physical monitor or a local remote session. If the screen is also black, the host display did not wake correctly. Press a key or move the mouse to wake it, then wait five seconds. If the local screen returns but Moonlight stays black, that alone does not prove the capture source is stale. Check three branches separately: the local display is actually rendering content; the Sunshine log shows a current capture/encode frame; and the Moonlight client is decoding a stream (not merely connected). A zero-resolution or missing display in the Sunshine web UI supports a capture-target problem; a healthy capture log with a black client points to the encoder, network, or client decode path.

## Verify the encoder output

If the display is active, check the encoder. In Sunshine's log, look for the last capture or encode line after sleep. A repeated 'no frame' or 'capture failed' entry means the encoder did not reattach to the display. Restart the Sunshine service once, then reconnect Moonlight. Do not restart the whole host yet.

## Run a verification test

With the host awake and the service restarted, connect Moonlight and wait ten seconds. If the desktop appears, the fix is confirmed. If the frame is still black, disconnect Moonlight, wake the host again, and reconnect once. A second black frame points to a display driver or sleep-state problem, not Moonlight.

## Rollback and recovery

If restarting the service does not help, reboot the host and retest. If the stream worked before a recent driver or Sunshine update, roll back that change. Keep a note of the last working configuration so you can restore it.

If these checks do not restore the frame, include the local display state, the last Sunshine capture/encode log lines, the active encoder, and the Moonlight client/device in your request. [Ask for help](/#consult) with your Sunshine log and display details.
