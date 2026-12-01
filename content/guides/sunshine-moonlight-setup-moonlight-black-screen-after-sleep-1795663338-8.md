---
title: "Moonlight Black Screen After Sleep: Verify the Host Display Before You Reconnect"
description: "Fix a Moonlight black screen after sleep by confirming the Sunshine host is rendering a live frame, then reconnecting cleanly. Step-by-step checks and a verification test."
seo_title: "Moonlight Black Screen After Sleep: Host Display Check"
seo_description: "Fix a Moonlight black screen after sleep by confirming the Sunshine host is rendering a live frame, then reconnecting cleanly. Step-by-step checks and a verification test."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-01T09:08:39+08:00
publishDate: 2026-12-01T09:08:39+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You put the host to sleep, woke it, reconnected in Moonlight, and now the stream opens on a black frame even though the session is clearly alive.

## Confirm the host is actually rendering

Before touching Moonlight, look at the physical monitor attached to the Sunshine host. If it is black or shows a lock screen, the capture source has nothing to send. Wake the machine with a real keyboard or mouse press, log in if prompted, and wait until the desktop is visible and stable. If the monitor stays dark after a normal wake, the problem is the host's sleep or display state, not the stream.

## Check the capture display in Sunshine

Open the Sunshine web UI and inspect the display or output selected for capture. After sleep, a host can re-enumerate monitors and hand the encoder a different or inactive output. Note which display is chosen, then confirm that same display is the one showing your desktop. If the selection points at a disconnected or dormant output, switch it to the active display and save.

## Reconnect with a clean session

Close the Moonlight stream completely rather than resuming it, then reconnect. An old session can hold a stale frame from before sleep. If the black frame persists, stop the Sunshine service, start it again, and reconnect once. This clears encoder state without changing your configuration.

## Verification test

With the host desktop visible and the correct display selected, start a stream and move a window across the screen. Seeing that motion confirms live frames are arriving. Then repeat the sleep and wake cycle once. If the desktop appears normally, the fix holds.

## Rollback note

If your changes make things worse, restore the previous display selection in Sunshine and restart the service. For a persistent **moonlight black screen after sleep**,

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult) with your host display and session details.
