---
title: "Moonlight Cannot Find Host: A Step-by-Step Discovery Check"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to diagnose the discovery step and restore the expected outcome."
seo_title: "Moonlight Cannot Find Host: A Step-by-Step Discovery Check"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to diagnose the discovery step and restore the expected outcome."
keywords:
  - "sunshine host not found"
date: 2026-12-06T11:08:31+08:00
publishDate: 2026-12-06T11:08:31+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are running Sunshine on your PC and Moonlight on your client, but Moonlight cannot find the host and pairing never starts.

## Confirm the Basics First

On the Sunshine host, open the web UI (usually https://localhost:47990) and verify the server is running. Check that the Host tab shows an active status. If the page does not load, Sunshine is not running—restart the service and wait 30 seconds.

Next, confirm both devices are on the same local network. A common cause of **sunshine host not found** is that the client is on a guest Wi-Fi or a different subnet. Compare the first three octets of each device's IP address; they should match (for example, 192.168.1.x).

## Check Firewall and Discovery Ports

Sunshine uses ports 47984–47989 and 48010 for discovery and streaming. On the host, open Windows Defender Firewall and ensure Sunshine has both private and public network permissions. If you use third-party security software, temporarily allow Sunshine through it.

On the Moonlight client, open the add-host dialog and enter the host's IP address manually instead of relying on automatic discovery. If the manual entry works, automatic discovery is being blocked—usually by firewall rules or network isolation.

## Verification Test

After making changes, fully close and reopen Moonlight. The host should appear in the list within 10 seconds. Select it and confirm the pairing PIN prompt appears on the Sunshine host. If the host appears and pairing starts, discovery is fixed.

## Rollback Note

If manual entry fails too, revert any firewall changes you made and test with both devices connected to the same router via Ethernet. This isolates whether Wi-Fi isolation is the cause.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

If the host still does not appear, [ask for help](/#consult) with your network details and Sunshine logs.
