---
title: "Moonlight Black Screen After Sleep: Fix the Host Frame Check"
description: "A practical fix for when Sunshine and Moonlight connect but the host sends a black frame after sleep. Step-by-step checks, a verification test, and a rollback note."
seo_title: "Moonlight Black Screen After Sleep: Fix the Host Frame Check"
seo_description: "A practical fix for when Sunshine and Moonlight connect but the host sends a black frame after sleep. Step-by-step checks, a verification test, and a rollback note."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-10T11:05:10+08:00
publishDate: 2026-12-10T11:05:10+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake the host, reconnect Moonlight, and the stream opens on a black frame instead of your desktop.

## Confirm the host is actually sending a frame

On the Sunshine host, open the Sunshine web UI and check the status page. If it shows an active session but no encoder activity, the host is not producing frames yet. On the Moonlight client, press Ctrl+Shift+Alt+Z to toggle the performance overlay. A black image with a low or zero frame rate confirms the host side, not the network.

## Check the display and wake state

Many sleep issues come from the host display staying off. Move the mouse or press a key on the host itself, then watch the physical monitor. If it stays dark, the display did not wake with the session. In Sunshine, confirm the display capture source still points to the active monitor, not a disconnected or secondary output. If the source changed after sleep, reselect it and save.

## Restart the encoder cleanly

Stop the current stream in Moonlight, then in the Sunshine web UI stop and restart the host service. Reconnect and check the overlay again. A frame rate above zero with a visible desktop means the encoder recovered. If it remains at zero, the capture source is still wrong.

## Verification test

Put the host to sleep, wake it, and reconnect Moonlight without touching the host keyboard. If the desktop appears within a few seconds and the overlay shows frames, the fix holds. Repeat once to confirm it is stable.

## Rollback note

If the black frame returns, revert the capture source change and restart the host service to return to the previous working state. For a guided check of your exact setup, [ask for help](/#consult).

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the problem persists, the likely cause is a **moonlight black screen after sleep** where the host display never wakes, so confirm the monitor wakes before reconnecting.
