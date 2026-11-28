---
title: "Moonlight Controller Not Working: Is Input Reaching the Host?"
description: "Controller input not reaching the host during a Moonlight stream? Follow these checks to isolate the input path and restore controller control."
seo_title: "Moonlight Controller Not Working: Fix Input Delivery in Stream"
seo_description: "Controller input not reaching the host during a Moonlight stream? Follow these checks to isolate the input path and restore controller control."
keywords:
  - "moonlight controller not working"
date: 2026-11-28T22:20:48+08:00
publishDate: 2026-11-28T22:20:48+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from Sunshine to Moonlight, the video runs, but your controller does nothing in the stream. That points to input delivery, not the stream itself. Here is how to isolate where the signal stops.

## Check the controller on the host first

Close Moonlight and plug the controller directly into the Sunshine host. Open the host's game controller settings and press a button. If the host sees input, the controller and cable are fine, and the problem is in the streaming path. If the host sees nothing, fix the controller or cable before touching Sunshine.

## Check Sunshine's input settings

Open the Sunshine web UI and review the input section. Confirm the controller is detected and that the correct input mode is selected. Save any change and restart the Sunshine service. Then reconnect Moonlight and test again. If the controller appears in Sunshine but still fails in stream, move to the client side.

## Check the Moonlight client

On the Moonlight device, open settings and confirm the controller is recognized. If you use a wireless controller, test with a wired connection to rule out pairing drops. Reconnect the session after any change. This is the most common place a **moonlight controller not working** issue is resolved.

## Verification test

Start a stream and open a simple input tester or game menu on the host. Press one button and watch for a response. A response means input delivery is restored. No response means the signal is still blocked between client and host.

## Rollback note

If a recent Sunshine or Moonlight update caused the failure, reinstall the previous version and retest before changing more settings. If the checks above do not restore input,

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult) with your host OS, client device, and controller model.
