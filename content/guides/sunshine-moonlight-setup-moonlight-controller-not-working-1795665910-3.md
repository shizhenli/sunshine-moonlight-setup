---
title: "Moonlight Controller Not Working: Input Delivery Check Before Reconnecting"
description: "Stream runs but controller input doesn't reach the Sunshine host? Follow this focused check to restore input delivery in Moonlight."
seo_title: "Moonlight Controller Not Working: Input Delivery Check Before Reconnecting"
seo_description: "Stream runs but controller input doesn't reach the Sunshine host? Follow this focused check to restore input delivery in Moonlight."
keywords:
  - "moonlight controller not working"
date: 2026-12-09T09:09:18+08:00
publishDate: 2026-12-09T09:09:18+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from Sunshine to Moonlight, but your controller presses never reach the host. This article walks you through a controlled diagnosis of the input delivery step so you can restore the expected outcome: controller does not work in stream.

## Check the client-side input path

First, confirm Moonlight is actually receiving the controller. On the Moonlight client, open the stream and press a button. If the host shows no reaction, minimize Moonlight and test the controller in the client OS (e.g., gamepad tester). If it fails there, the problem is before Moonlight—reconnect the controller or replace the cable. If it works, proceed.

## Verify Sunshine's input handling

On the Sunshine host, open the web UI and check the Applications tab. Ensure the launched app is not set to a mode that ignores gamepads. Then review the Sunshine log for input device detection lines. If the log shows no controller enumerated while Moonlight is connected, the host is not seeing the virtual gamepad. Restart the Sunshine service, then reconnect Moonlight and test again.

## Run a verification test

With the stream active, open a simple input tester on the host (e.g., the OS game controller panel). Press each button and move each stick. If inputs appear, the **moonlight controller not working** issue is resolved. If not, note which inputs fail—this narrows the fault to a specific mapping or driver layer.

## Rollback and recovery

If a recent Sunshine update or configuration change preceded the failure, revert that change and restart the service. Keep a note of the working configuration so you can restore it quickly.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If these checks do not restore input, [ask for help](/#consult) with your Sunshine log and client details.
