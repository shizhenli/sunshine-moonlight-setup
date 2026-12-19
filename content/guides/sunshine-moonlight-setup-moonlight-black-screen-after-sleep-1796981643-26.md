---
title: "After Sleep, Only a Black Frame: Confirm the Host Display Wakes"
description: "Fix Moonlight black screen after sleep by checking the host display wake state, interpreting the frame, and running a controlled verification test."
seo_title: "Moonlight Black Screen After Sleep: Verify Host Display Wake State"
seo_description: "Fix Moonlight black screen after sleep by checking the host display wake state, interpreting the frame, and running a controlled verification test."
keywords:
  - "moonlight black screen after sleep"
date: 2026-12-19T11:08:33+08:00
publishDate: 2026-12-19T11:08:33+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You connect to your Sunshine host after it wakes from sleep, but Moonlight shows a black frame instead of your desktop.

## Check the host display state first

On the host, press a key or move the mouse to wake the physical display. Wait five seconds, then look at the monitor. If the monitor stays dark while the PC is clearly running, the display did not wake with the system. That is the likely cause of the **moonlight black screen after sleep**.

Next, open the Sunshine web UI and confirm the host is streaming and the correct display is selected. If the selected display is the one that stayed asleep, Sunshine captures a black frame.

## Interpret the results

If the physical monitor wakes and shows the desktop, reconnect Moonlight. A normal desktop image means the display wake was the only issue. If the monitor wakes but Moonlight still shows black, check whether the selected display in Sunshine matches the monitor you just woke. A mismatch means Sunshine is capturing a different, inactive output.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the monitor never wakes, stop here and wake it manually before reconnecting. Do not keep reconnecting, because each attempt captures the same black frame.

## Verification test

Put the host to sleep, wake it, and wait for the display to show the desktop before opening Moonlight. Connect once. If the desktop appears, the fix holds. If black returns, note whether the monitor was awake at connection time; that tells you whether the display or the encoder is responsible.

## Recovery note

If changes make streaming worse, revert the display selection in Sunshine to its previous value and reconnect. For a guided diagnosis, [Ask for help](/#consult).
