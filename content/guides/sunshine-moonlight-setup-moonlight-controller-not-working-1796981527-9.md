---
title: "Moonlight Controller Not Working: Fix Input Delivery Before Reconnecting"
description: "Moonlight controller not working in stream? Diagnose input delivery between Sunshine host and Moonlight client with these step-by-step checks."
seo_title: "Moonlight Controller Not Working: Fix Input Delivery Before Reconnecting"
seo_description: "Moonlight controller not working in stream? Diagnose input delivery between Sunshine host and Moonlight client with these step-by-step checks."
keywords:
  - "moonlight controller not working"
date: 2026-12-15T09:09:08+08:00
publishDate: 2026-12-15T09:09:08+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are streaming from your Sunshine host to Moonlight, but your controller input never reaches the host—the stream runs, yet the game ignores every button press.

## Check the controller in Moonlight's input settings

Open Moonlight's settings and look at the input or controller section. Confirm your controller appears there and is not listed as disconnected or unsupported. If it is missing, Moonlight is not receiving the device at all—reconnect it and refresh the client before continuing. If it appears but input still fails, move to the host side.

## Verify Sunshine's input configuration

On the Sunshine host, open the web UI and inspect the input settings. Make sure the controller is detected by the host operating system first—check the OS game controller panel. If the host does not see it, Sunshine cannot forward it. If the host sees it but Sunshine does not, restart the Sunshine service and recheck. Also confirm no other application is capturing the controller exclusively.

## Run a controlled verification test

Disconnect and reconnect the controller, then start a fresh stream. Open a simple input tester on the host (such as a gamepad test page) and press each button and stick. If inputs register there, the controller path is working; if not, the failure is between client and host. Note exactly which inputs fail—this narrows whether it is a mapping or delivery issue.

## Rollback and recovery

If you changed input settings during diagnosis, revert them to the previous working state before retesting. If the controller worked before a Sunshine update, roll back that version and confirm input returns. Keep a note of the last known-good configuration so you can restore it quickly.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If these checks do not restore input, the issue may need deeper inspection of your **moonlight controller not working** setup. [Ask for help](/#consult) with your host and client details.
