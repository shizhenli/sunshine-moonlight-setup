---
title: "Moonlight Controller Not Working: Diagnose Input Delivery Before Reconnecting"
description: "Stream runs but controller input doesn't reach the host? Follow these checks to diagnose and restore controller input in Sunshine and Moonlight."
seo_title: "Moonlight Controller Not Working: Diagnose Input Delivery Before Reconnecting"
seo_description: "Stream runs but controller input doesn't reach the host? Follow these checks to diagnose and restore controller input in Sunshine and Moonlight."
keywords:
  - "moonlight controller not working"
date: 2026-12-10T09:06:06+08:00
publishDate: 2026-12-10T09:06:06+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You start a Moonlight stream, the video plays fine, but your controller does nothing in-game. This is a common **moonlight controller not working** issue where input never reaches the Sunshine host.

## Check the client-side controller connection

First, confirm Moonlight sees your controller. In Moonlight, open Settings > Input. If your controller appears, note its type (Xbox, PlayStation, etc.). If it doesn't appear, the problem is before streaming: reconnect the controller, try another USB port or Bluetooth pairing, and verify it works in another app. A controller that doesn't show in Moonlight cannot send input.

## Verify Sunshine input settings

On the host, open the Sunshine web UI (usually https://localhost:47990). Go to Configuration > Input. Ensure "Enable gamepad input" is checked. If you use a virtual controller (ViGEmBus), confirm the driver is installed and the service is running. Without this, Sunshine may receive input but fail to present it as a gamepad to the game.

## Test with a known input

Start a stream and open a simple gamepad tester on the host (or a text editor for keyboard input). Press buttons on your controller. If the tester shows no response, input isn't reaching the host. If it does respond, the issue is game-specific (e.g., the game needs a different controller API).

## Rollback and recovery

If you recently changed input settings, revert them: disable any virtual controller toggle, restart the Sunshine service, and reconnect. This restores the previous working state before further changes.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If these steps don't resolve it, [ask for help](/#consult) with your Moonlight and Sunshine versions and controller model.
