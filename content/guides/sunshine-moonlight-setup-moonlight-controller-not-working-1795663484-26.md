---
title: "Moonlight Controller Not Working: Diagnose Input Delivery in the Stream"
description: "Stream runs but controller input doesn't reach the host? Follow these targeted checks to diagnose and restore controller input in Sunshine/Moonlight."
seo_title: "Moonlight Controller Not Working: Fix Input Delivery in Stream"
seo_description: "Stream runs but controller input doesn't reach the host? Follow these targeted checks to diagnose and restore controller input in Sunshine/Moonlight."
keywords:
  - "moonlight controller not working"
date: 2026-12-06T09:09:00+08:00
publishDate: 2026-12-06T09:09:00+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're streaming from your Sunshine host to Moonlight, the picture is fine, but your controller does nothing. This is a focused diagnosis of input delivery, not a general setup guide.

## Check the Client-Side Controller Handoff

First, confirm Moonlight sees the controller. In Moonlight, open Settings > Input. If your controller is listed, Moonlight recognizes it. If it's absent, the problem is before the stream: reconnect the controller, try another USB port or Bluetooth pairing, and recheck. When it appears, proceed.

## Verify the Stream's Input Mode

Next, check how Moonlight is passing input. In the stream overlay or settings, ensure the input mode is set to the controller, not keyboard/mouse emulation. Some clients default to a virtual gamepad that Sunshine may not map. Switch to the physical controller option and test again.

## Inspect Sunshine's Controller Mapping

On the host, open the Sunshine web UI and go to Configuration > Input. Confirm a gamepad is detected and mapped. If the host lists no controller while the client does, the stream isn't forwarding input. Restart the Sunshine service, then reconnect from Moonlight. This is the most common cause of **moonlight controller not working** when video is healthy.

## Run a Verification Test

Open a game or a controller tester on the host. Press a button. If the host registers input, the fix is confirmed. If not, note whether the client still lists the controller. That distinction tells you whether the failure is client detection or host mapping.

## Rollback and Recovery

If changes make things worse, revert the input mode in Moonlight and restart Sunshine to its previous configuration. Keep a note of the original mapping before editing.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the host still ignores input after these checks, [ask for help](/#consult) with your client and host input screenshots.
