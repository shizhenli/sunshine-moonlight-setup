---
title: "Moonlight Controller Not Working? Fix Input Delivery in Sunshine Streams"
description: "Controller input not reaching your Sunshine host? Follow these practical steps to diagnose and restore controller functionality in Moonlight streams."
seo_title: "Moonlight Controller Not Working: Fix Input Delivery in Sunshine Streams"
seo_description: "Controller input not reaching your Sunshine host? Follow these practical steps to diagnose and restore controller functionality in Moonlight streams."
keywords:
  - "moonlight controller not working"
date: 2026-12-02T11:08:20+08:00
publishDate: 2026-12-02T11:08:20+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're streaming from Sunshine to Moonlight, but your controller inputs aren't reaching the host—here's how to fix it.

## Check Moonlight's Input Settings

Open Moonlight and navigate to Settings > Input. Ensure your controller is detected and selected as the active input device. If it's listed but not working, try toggling the "Use controller" option off and on. Also, verify that the controller is connected before launching the stream—Moonlight sometimes misses hot-plugged devices.

## Verify Host-Side Controller Recognition

On the Sunshine host, open the Sunshine web UI (usually https://localhost:47990). Go to the Configuration > Input tab. Confirm that "Enable gamepad" is checked and that the correct controller type is selected (e.g., Xbox, PlayStation). If your controller isn't listed, reconnect it to the host directly and refresh the page.

## Test with a Simple Input Monitor

Launch a stream and open a gamepad tester (e.g., gamepad-tester.com) on the host. Press buttons on your controller. If the tester shows no input, the issue is between Moonlight and the host. If it shows input but the game doesn't respond, the problem is within the game's controller settings.

## Rollback and Recovery

If you recently updated Sunshine or Moonlight, revert to the previous version. Uninstall the current version, install the older release, and re-pair your client. This often resolves compatibility issues causing **moonlight controller not working**.

## Final Verification

After making changes, restart both Sunshine and Moonlight, reconnect, and test in a stream. If the controller still doesn't work, consult the Sunshine logs for input-related errors. For personalized assistance,

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult).
