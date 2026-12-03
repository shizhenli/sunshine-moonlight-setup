---
title: "Moonlight Can't Find the Host? A Step-by-Step Discovery Check"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to restore host discovery and pairing."
seo_title: "Moonlight Can't Find the Host? A Step-by-Step Discovery Check"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to restore host discovery and pairing."
keywords:
  - "sunshine moonlight not connecting"
date: 2026-11-30T09:08:22+08:00
publishDate: 2026-11-30T09:08:22+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are running Sunshine on your host, but Moonlight on your client cannot find the host or pair with it, leaving you stuck before any diagnosis.

## Confirm the Host Is Actually Running

Open Sunshine on the host and check the system tray or dashboard. The status should show that the service is active and listening. If it is stopped, start it and wait ten seconds. A stopped service explains why Moonlight sees nothing, so this is the first thing to rule out.

## Check the Network Path

Make sure both devices are on the same local network and that the host's firewall allows Sunshine's ports. On the host, verify the local IP address and note it. On the client, try adding the host manually by IP instead of relying on automatic discovery. If manual entry works, discovery is the failing layer; if it fails, the connection path is blocked.

## Verify Pairing State

In Moonlight, remove any stale host entry, then attempt pairing again. On the host, watch for a PIN prompt. If no prompt appears, the client request is not reaching Sunshine. Restart both the Sunshine service and the Moonlight app, then retry. This addresses the common **sunshine moonlight not connecting** loop where the client waits indefinitely.

## Verification Test

After these changes, open Moonlight and refresh the host list. A correct result is the host appearing within a few seconds, or a successful manual add by IP followed by a PIN prompt. If the host still does not appear, stop here and gather the host IP, firewall status, and any error text before changing more settings.

## Rollback Note

If manual IP entry or firewall changes make things worse, revert to automatic discovery and restore the previous firewall rule, then retest. Keep a note of what you changed so you can undo it cleanly.

For a guided diagnosis of your exact setup, [ask for help](/#consult).

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
