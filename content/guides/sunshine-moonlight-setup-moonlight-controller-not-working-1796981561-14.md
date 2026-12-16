---
title: "Moonlight Controller Not Working: Verify Input Reaches the Host"
description: "Moonlight controller not working in stream? Follow these checks to confirm whether input reaches the Sunshine host and recover your controller without reinstalling everything."
seo_title: "Moonlight Controller Not Working: Verify Input Reaches the Host"
seo_description: "Moonlight controller not working in stream? Follow these checks to confirm whether input reaches the Sunshine host and recover your controller without reinstalling everything."
keywords:
  - "moonlight controller not working"
date: 2026-12-16T11:08:36+08:00
publishDate: 2026-12-16T11:08:36+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from Sunshine to Moonlight, the picture is fine, but your controller presses never reach the host. This is a delivery problem, not a display problem, so diagnose the input path before changing encoder settings.

## Check the client sees the controller

Connect the controller to the Moonlight client device, not the host. Open Moonlight and look at the controller indicator on the stream tile or in settings. If it shows no controller, the client OS has not claimed the device. Reconnect it, then reopen Moonlight so it re-enumerates input. If the indicator appears, the client sees it and the fault is downstream.

## Check what the host receives

On the Sunshine host, open the Sunshine web UI and confirm the stream session is active. Then test the controller in a local app on the host, such as a gamepad tester. If local input works but streamed input does not, Sunshine is not forwarding the client's virtual gamepad. Restart the Sunshine service once, then reconnect from Moonlight. If local input also fails, the host has a driver or USB problem, not a streaming problem.

## Verification test

Start a stream and open the same gamepad tester on the host. Press one button and watch for a response. A response means input delivery is restored. No response while the client indicator is present means the virtual gamepad is not being created; stop the stream, reconnect, and retest once.

## Rollback and recovery

If a recent Sunshine update or controller driver change preceded the failure, revert that change and retest before making further edits. Keep a note of the working controller configuration so you can restore it.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the **moonlight controller not working** symptom persists after these checks, [Ask for help](/#consult) with your client indicator state and host tester result.
