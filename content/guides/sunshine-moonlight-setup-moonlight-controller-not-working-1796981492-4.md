---
title: "Controller Input Not Reaching the Host: A Pre-Diagnosis Check"
description: "Moonlight controller not working in stream? Run this controlled pre-diagnosis to check input delivery from client to Sunshine host before deeper troubleshooting."
seo_title: "Controller Input Not Reaching the Host: A Pre-Diagnosis Check"
seo_description: "Moonlight controller not working in stream? Run this controlled pre-diagnosis to check input delivery from client to Sunshine host before deeper troubleshooting."
keywords:
  - "moonlight controller not working"
date: 2026-12-13T11:08:33+08:00
publishDate: 2026-12-13T11:08:33+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from your Sunshine host to a Moonlight client, the video looks fine, but your controller presses never reach the host. Before you reinstall drivers or reset the pairing, run this controlled check to confirm where input delivery stops.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Confirm the client sees the controller

Connect the controller to the Moonlight client device, not the host. Open the client's input or gamepad settings and press a button. If the client does not register the press, the problem is local to the client or cable, and no Sunshine setting will fix it. If the client registers input, continue.

## Check the stream input mode

In Moonlight, open the stream settings and verify the input mode matches your controller type. A mismatch here is a common cause of **moonlight controller not working** even when the client detects the device. Switch the mode, disconnect, and reconnect the stream so the change applies.

## Verify on the host side

On the Sunshine host, open a controller test page or the Sunshine input log. Press a button on the client controller. If the host shows no input at all, the stream is not forwarding events; if it shows input but the game ignores it, the issue is inside the game's controller configuration. Record which of these two results you see before changing anything else.

## Verification test

Reconnect the stream and press a single button. The expected result is that the host test page registers that press. If it does, input delivery is restored; if not, note the exact step where it failed.

## Rollback note

If a settings change makes things worse, revert the input mode to its previous value and reconnect before trying another fix. Keep a note of the original setting so recovery is quick. For a guided diagnosis, [Ask for help](/#consult).
