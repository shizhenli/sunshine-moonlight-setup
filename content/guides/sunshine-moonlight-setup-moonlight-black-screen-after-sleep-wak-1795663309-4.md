---
title: "Moonlight Black Screen After Sleep: Check Wake, Display, and Encoder in Order"
description: "Fix Moonlight's black screen after sleep by checking host wake, display output, and encoder state in sequence, with a verification test and rollback steps."
seo_title: "Moonlight Black Screen After Sleep: Check Wake, Display, and Encoder in Order"
seo_description: "Fix Moonlight's black screen after sleep by checking host wake, display output, and encoder state in sequence, with a verification test and rollback steps."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-11-29T11:06:54+08:00
publishDate: 2026-11-29T11:06:54+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You reconnect Moonlight after the host sleeps, the stream connects, but Sunshine sends only a black frame. This is a controlled diagnosis of that exact failure.

## Step 1: Confirm the host actually woke

On the Sunshine host, check that the machine is awake and logged in, not at the lock screen or a blank screensaver. Move the mouse or press a key, then wait ten seconds. If the display stays dark, the host did not fully wake; wake it locally and reconnect. If the desktop appears, proceed.

## Step 2: Check the display output

With the host awake, confirm the monitor or virtual display is active and not duplicated into a disabled output. In Sunshine, open the configuration and verify the display capture target matches the active monitor. If the host has no physical monitor attached, ensure a virtual display is running. A black frame with a connected stream usually means Sunshine is capturing an inactive or disconnected output.

## Step 3: Check the encoder state

Restart the Sunshine service after the host wakes. Then reconnect Moonlight. If the stream is still black, switch the encoder in Sunshine to a different option, apply, and reconnect. This addresses the **Moonlight Black Screen After Sleep: Wake, Display, Encoder** handoff where the encoder resumes on a stale surface.

## Verification test

Play a short video or open a window with motion on the host, then reconnect Moonlight. If you see motion, the fix holds. If the frame is still black, note which step changed behavior.

## Rollback and recovery

If switching the encoder makes things worse, revert to the original encoder setting and restart Sunshine. If the host becomes unreachable, reboot it locally and reconnect. For a guided check of your host configuration, [ask for help](/#consult).

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
