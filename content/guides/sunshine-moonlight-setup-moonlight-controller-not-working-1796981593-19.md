---
title: "Moonlight Controller Not Working: Fix Input Delivery Before You Reconnect"
description: "Stream runs but controller input never reaches the Sunshine host. Follow these checks to isolate the input path, verify delivery, and recover without losing your session."
seo_title: "Moonlight Controller Not Working in Stream? Fix Input Delivery"
seo_description: "Stream runs but controller input never reaches the Sunshine host. Follow these checks to isolate the input path, verify delivery, and recover without losing your session."
keywords:
  - "moonlight controller not working"
date: 2026-12-18T11:08:36+08:00
publishDate: 2026-12-18T11:08:36+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You start a stream from Sunshine to Moonlight, the video looks fine, but your controller does nothing in the game. That is the exact moment to stop reconnecting and check the input path instead.

## Confirm the controller reaches Moonlight

Close the stream and open Moonlight's main menu. Move a stick or press a button; if the client UI responds, the controller is visible to Moonlight. If it does not, fix the client-side connection first: reseat the USB cable, replace batteries, or re-pair Bluetooth. A controller that is invisible in the menu cannot work in stream.

## Check Sunshine's input handling

On the host, open the Sunshine web UI and look at the current session. Confirm the controller appears under the input devices for that app. If it is missing, stop the stream, unplug and replug the controller on the host, then start a fresh session. If it appears but the game ignores it, the problem is inside the stream's input mapping, not the physical connection.

## Verify with a simple test

Start a stream and open a basic input tester or a game with an on-screen prompt. Press one button and watch for a response. No response at all means input is not arriving; a delayed or wrong response means mapping is off. This separates a dead input path from a configuration mismatch.

## Recover safely

If changes make things worse, revert the last Sunshine input setting and restart the host service before reconnecting. Keep a note of the original value so you can roll back cleanly.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the controller still fails after these checks, the issue is likely in the host's input backend rather than Moonlight itself. [Ask for help](/#consult) with your Sunshine version and session details so the **moonlight controller not working** case can be diagnosed precisely.
