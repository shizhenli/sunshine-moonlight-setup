---
title: "Moonlight Can't Find Sunshine Host: A Step-by-Step Discovery Check"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow this controlled diagnosis to restore host discovery and get back to streaming."
seo_title: "Moonlight Can't Find Sunshine Host: A Step-by-Step Discovery Check"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow this controlled diagnosis to restore host discovery and get back to streaming."
keywords:
  - "sunshine host not found"
date: 2026-11-30T11:08:19+08:00
publishDate: 2026-11-30T11:08:19+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're at the Moonlight client, expecting to see your Sunshine host, but the list is empty or pairing fails—this guide walks you through a controlled check before you change anything drastic.

## Check the Host's Network Presence

On the Sunshine machine, open a terminal and run `ipconfig` (Windows) or `ip addr` (Linux/macOS). Note the IPv4 address. Then, from the Moonlight device, ping that address. If the ping fails, the devices are on different subnets or the host firewall is blocking ICMP. If it succeeds, move to the next check.

## Verify Sunshine Is Listening

On the host, run `netstat -an | findstr 47989` (Windows) or `ss -tuln | grep 47989` (Linux). Port 47989 is Sunshine's default HTTP port. If nothing is listening, Sunshine isn't running or is bound to a different port. Start Sunshine and confirm the tray icon shows it's active. If it's running but not listening, check the Sunshine config for a custom port.

## Confirm Discovery Broadcast

Moonlight relies on mDNS for automatic discovery. On the host, ensure the Sunshine service is allowed through the firewall for both private and public networks. Temporarily disable the firewall and refresh Moonlight's host list. If the host appears, re-enable the firewall and add an explicit inbound rule for Sunshine. If it still doesn't appear, add the host manually by IP in Moonlight—this bypasses discovery and tests pairing directly.

## Verification Test

After adding the host manually, attempt to pair. A successful PIN prompt confirms the network path and Sunshine service are functional. If pairing fails, the issue is authentication, not discovery.

## Rollback Note

If manual addition works but automatic discovery doesn't, revert any firewall changes you made and instead keep the manual host entry as a stable workaround. This avoids exposing ports unnecessarily.

If these steps still leave you with a **sunshine host not found** error, [ask for help](/#consult) with your network details and Sunshine logs.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
