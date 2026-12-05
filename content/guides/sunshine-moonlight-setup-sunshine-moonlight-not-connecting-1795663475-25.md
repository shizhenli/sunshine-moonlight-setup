---
title: "Sunshine Moonlight Not Connecting: Fix Host Discovery Before Pairing"
description: "Moonlight can't find your Sunshine host? Follow these practical checks to diagnose discovery and pairing issues before streaming."
seo_title: "Sunshine Moonlight Not Connecting? Fix Host Discovery"
seo_description: "Moonlight can't find your Sunshine host? Follow these practical checks to diagnose discovery and pairing issues before streaming."
keywords:
  - "sunshine moonlight not connecting"
date: 2026-12-05T11:08:24+08:00
publishDate: 2026-12-05T11:08:24+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're running Sunshine on your host PC and Moonlight on your client device, but Moonlight shows no host or fails to pair, leaving you stuck at the "cannot find the host" step.

## Check Basic Network Connectivity

First, confirm both devices are on the same local network. On the host, open a command prompt and run `ipconfig` (Windows) or `ifconfig` (Linux/macOS) to note the IP address. On the client, ping that IP. If the ping fails, your devices aren't reachable—check Wi-Fi/Ethernet connections and ensure no VPN is isolating them. If ping succeeds, proceed.

## Verify Sunshine Is Running and Accessible

On the host, open a browser and go to `https://localhost:47990`. If the Sunshine web UI loads, the service is running. If not, restart Sunshine. Next, check the firewall: ensure TCP port 47989 and UDP ports 47998-48000 are allowed. Temporarily disable the firewall to test—if Moonlight then finds the host, re-enable and add exceptions.

## Confirm Moonlight's Discovery Method

In Moonlight, go to "Add Host" and try entering the host's IP manually. If it connects, the issue is automatic discovery (mDNS). Ensure both devices are on the same subnet and that mDNS is not blocked by router settings. Also, verify Sunshine's configuration file (`sunshine.conf`) does not have `origin_web_ui_allowed` set to `wan` unless intended.

## Verification Test

After these checks, restart Moonlight and attempt to add the host again. If the host appears and pairing completes, the issue is resolved. If not, note any error messages.

## Rollback and Recovery

If changes to firewall or network settings cause new problems, revert them. For Sunshine, you can reset configuration by deleting `sunshine.conf` and restarting the service. If you're still stuck, [ask for help](/#consult) for a controlled diagnosis.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

Remember, **sunshine moonlight not connecting** often stems from discovery or firewall issues—work through these steps methodically.
