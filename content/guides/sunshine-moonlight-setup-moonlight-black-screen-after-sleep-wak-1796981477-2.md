---
title: "Moonlight Black Screen After Sleep: Isolate Wake, Display, or Encoder"
description: "A practical troubleshooting walkthrough to isolate whether wake, display, or encoder causes Moonlight's black frame after sleep, with exact checks and a verification test."
seo_title: "Moonlight Black Screen After Sleep: Isolate Wake, Display, or Encoder"
seo_description: "A practical troubleshooting walkthrough to isolate whether wake, display, or encoder causes Moonlight's black frame after sleep, with exact checks and a verification test."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-12T11:12:51+08:00
publishDate: 2026-12-12T11:12:51+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

## Start with the host, not the client

You reconnect after sleep and Moonlight shows a black frame even though the stream connects. Treat this as a host-side frame problem and isolate wake, display, and encoder in that order.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check 1: Confirm the host actually woke

On the Sunshine host, open a local terminal and run `who` or check the login screen. If the host is still asleep or locked at the firmware level, Moonlight may connect to a stale session and receive black frames. Result: if the host is asleep, wake it locally and reconnect. If it is awake, move on.

## Check 2: Verify the display is active

Run `xrandr --query` on Linux or check Display settings on Windows. Look for an active output with a non-zero resolution. A sleeping monitor or disconnected virtual display can leave Sunshine capturing an empty surface. Result: if no active output appears, re-enable the display or set a persistent virtual display, then reconnect.

## Check 3: Confirm the encoder is producing frames

In Sunshine's log, look for encoder initialization and frame submission lines after the wake event. If the encoder restarted but reports zero frames, the capture source is likely blank. Restart the Sunshine service once and watch for a fresh encoder session. This is the point where **Moonlight Black Screen After Sleep: Wake, Display, Encoder** stops being guesswork.

## Verification test

Reconnect from Moonlight and move the mouse on the host. If the pointer appears but the background stays black, the encoder is capturing an empty display. If the whole frame returns, the wake path was the fault.

## Rollback and recovery

If restarting Sunshine makes things worse, stop the service, restore your previous Sunshine configuration backup, and reboot the host before reconnecting. For a guided diagnosis, [Ask for help](/#consult).
