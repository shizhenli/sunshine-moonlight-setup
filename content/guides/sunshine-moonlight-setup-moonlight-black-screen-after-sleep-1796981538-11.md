---
title: "Moonlight Black Screen After Sleep: Capture the Host Frame"
description: "A practical fix for Moonlight black screen after sleep: check the host's captured frame, test display wake, and recover the stream without guessing."
seo_title: "Moonlight Black Screen After Sleep: Capture the Host Frame"
seo_description: "A practical fix for Moonlight black screen after sleep: check the host's captured frame, test display wake, and recover the stream without guessing."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-15T11:08:34+08:00
publishDate: 2026-12-15T11:08:34+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You connect to your Sunshine host after it wakes from sleep, but the stream shows only a black frame.

## Check the host's captured frame first

On the host, open Sunshine's web UI and go to the Troubleshooting or Logs area. Start a stream from Moonlight, then look for the video capture or encoder line. If it reports a frame size of 0x0, no frames captured, or a display that is not active, the host is sending a black frame because it has no display surface to capture. If it reports a normal resolution and frames captured, the problem is downstream in encoding or transport.

## Wake the display before reconnecting

After sleep, the host's display may stay off even though the machine is awake. Press a key or move the mouse on the host to wake the monitor, then wait a few seconds. In Sunshine, confirm the display is listed as active. Reconnect from Moonlight and check whether the black frame is replaced by the desktop. If the display stays inactive, set the host to keep the display awake while streaming.

## Verification test

With Moonlight connected, move the host mouse and watch for cursor movement in the stream. Then open a window on the host. If the stream updates, the capture path is working and the earlier black frame was a wake timing issue. If it stays black, return to the log and note the exact capture or encoder error.

## Rollback and recovery

If changes make things worse, revert your Sunshine display or encoder settings to the previous values and restart the Sunshine service. Keep the host awake and reconnect once to confirm the stream returns.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

For a controlled diagnosis of this **moonlight black screen after sleep** case, [Ask for help](/#consult).
