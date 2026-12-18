---
title: "Moonlight Black Screen After Sleep: Verify the Encoder Before You Reconnect"
description: "Fix Moonlight black screen after sleep by checking the encoder state on the Sunshine host, interpreting frame output, and running a verification test before reconnecting."
seo_title: "Moonlight Black Screen After Sleep: Encoder Check for Wake and Display"
seo_description: "Fix Moonlight black screen after sleep by checking the encoder state on the Sunshine host, interpreting frame output, and running a verification test before reconnecting."
keywords:
  - "Moonlight Black Screen After Sleep: Wake, Display, Encoder"
date: 2026-12-18T09:09:09+08:00
publishDate: 2026-12-18T09:09:09+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You wake the host, reconnect Moonlight, and get a black frame even though the stream says connected.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check the encoder state first

On the Sunshine host, open the Sunshine web UI and look at the current session. If it shows an active stream but the encoder is idle or errored, the host is not producing frames. That is your black frame source. If the encoder shows active but the client is still black, move to the display check below.

## Confirm the display is awake

After sleep, the host display may not have re-initialized. Check that the monitor is on and showing the desktop locally. If the local screen is also black, the host did not wake its display, and Moonlight has nothing to capture. Wake the display with a local input, then check the Sunshine UI again.

## Run the verification test

Stop the stream in Moonlight. On the host, start a local screen recording or open a video. Reconnect Moonlight. If the client now shows the desktop, the wake path was the fault. If it stays black while the local screen works, the encoder did not recover and needs a restart.

## Rollback and recovery

If restarting the encoder does not fix it, revert any recent Sunshine configuration change and reboot the host. Do not re-pair unless the client cannot connect at all. For a controlled diagnosis of this **Moonlight Black Screen After Sleep: Wake, Display, Encoder** failure, capture the Sunshine log lines around the wake event before changing settings again. If the log shows encoder initialization failing repeatedly, stop retrying and [Ask for help](/#consult) with the log excerpt.
