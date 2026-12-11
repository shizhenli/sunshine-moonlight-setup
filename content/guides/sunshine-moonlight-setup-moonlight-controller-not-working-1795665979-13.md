---
title: "Moonlight Controller Not Working: Check the Host Input Path Before Reconnecting"
description: "Stream runs but controller input never reaches the Sunshine host? Follow this controlled check of the client input path, then verify with a simple test."
seo_title: "Moonlight Controller Not Working: Check the Host Input Path Before Reconnecting"
seo_description: "Stream runs but controller input never reaches the Sunshine host? Follow this controlled check of the client input path, then verify with a simple test."
keywords:
  - "moonlight controller not working"
date: 2026-12-11T09:09:09+08:00
publishDate: 2026-12-11T09:09:09+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You start a stream from Moonlight to your Sunshine host, the video looks fine, but the controller does nothing in the game. This is a common **moonlight controller not working** symptom, and it almost always sits on the client input path rather than the video path. Work through the checks below in order and note the exact result of each.

## Confirm the controller is seen by the client

Close the stream and open Moonlight's settings. Look for the input or controller section and check whether your pad is listed as connected. If it is absent, the client never captured it, so the host cannot receive it. Reconnect the controller while Moonlight is open, then reopen the stream and retest. If it appears, move to the next section.

## Check how the stream was launched

Launch the stream from the Moonlight app itself, not from a desktop shortcut that may start a second instance. If you use a virtual gamepad or remapping tool, disable it temporarily; these tools can claim the device before Moonlight does. After each change, start a fresh stream rather than resuming an old session.

## Verification test

On the host, open a simple input tester or a text field. Press buttons and move the stick. If the host shows no input at all, the problem is delivery. If input appears but the game ignores it, the issue is inside the game's controller settings, not Moonlight.

## Rollback and recovery

If a change makes things worse, undo only the last step: re-enable the remapping tool, restore the previous launch method, and reconnect the controller. Keep one change at a time so you always know what to revert.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the host still receives nothing after these checks, [ask for help](/#consult) with your client version and test result.
