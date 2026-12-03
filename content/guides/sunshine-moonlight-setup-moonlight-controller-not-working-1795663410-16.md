---
title: "Controller Input Lost in Moonlight Stream: A Step-by-Step Fix"
description: "Controller input not reaching the host during a Moonlight stream? Follow these practical checks to diagnose and restore controller functionality in Sunshine."
seo_title: "Moonlight Controller Not Working in Stream? Fix Input Delivery"
seo_description: "Controller input not reaching the host during a Moonlight stream? Follow these practical checks to diagnose and restore controller functionality in Sunshine."
keywords:
  - "moonlight controller not working"
date: 2026-12-03T11:08:38+08:00
publishDate: 2026-12-03T11:08:38+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from your Sunshine host to a Moonlight client, but the controller does nothing in the stream even though the video and audio work. This is a common **moonlight controller not working** scenario, and it usually comes down to how the client passes input to the host. Here is a focused way to find the break.

## Check the client-side controller detection

First, confirm Moonlight sees your controller. On the client, open Moonlight's settings or the stream overlay and look for a controller indicator. If it shows no controller, the problem is before streaming: reconnect the controller, try a different USB port or cable, and on mobile make sure the controller is paired in the system settings. If Moonlight shows the controller but the host ignores it, move to the next step.

## Verify Sunshine's input handling

On the host, open the Sunshine web UI and check the Input section. Make sure the correct input driver is selected for your setup (e.g., ViGEmBus on Windows for virtual gamepads). If the driver is missing or outdated, install or update it, then restart the Sunshine service. Also confirm no other software is capturing the controller exclusively.

## Run a verification test

Start a stream and open a simple controller test page or game on the host. Press buttons and watch for input. If the host registers input now, the issue was client detection or the input driver. If not, note whether the client still shows the controller as connected.

## Rollback and recovery

If changes made things worse, revert the input driver selection or reinstall the previous driver version, then restart Sunshine. Keep a note of working settings before experimenting.

If these steps do not restore input,

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult) with your Moonlight and Sunshine versions and what the verification test showed.
