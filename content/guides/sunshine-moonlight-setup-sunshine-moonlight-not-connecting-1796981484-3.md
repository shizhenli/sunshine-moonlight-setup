---
title: "Sunshine Moonlight Not Connecting: Diagnose the Host Discovery Step"
description: "Moonlight can't find your Sunshine host? Follow these practical steps to diagnose the discovery step before pairing, with a verification test and rollback."
seo_title: "Sunshine Moonlight Not Connecting: Fix Host Discovery"
seo_description: "Moonlight can't find your Sunshine host? Follow these practical steps to diagnose the discovery step before pairing, with a verification test and rollback."
keywords:
  - "sunshine moonlight not connecting"
date: 2026-12-13T09:09:06+08:00
publishDate: 2026-12-13T09:09:06+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are stuck at the Moonlight cannot find the host step, and you want to restore the expected outcome: Moonlight should see your Sunshine host.

## Check the Basics First

Start by confirming both devices are on the same local network. On the Sunshine host, open a terminal and run `ipconfig` (Windows) or `ip addr` (Linux/macOS). Note the IPv4 address—it should look like 192.168.x.x or 10.x.x.x. On the Moonlight client, check its IP address. If the first three octets differ (e.g., 192.168.1.x vs 192.168.2.x), they are on separate subnets, and discovery will fail. Result interpretation: same subnet means discovery should work; different subnets require manual host addition.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

Next, verify Sunshine is actually running. On the host, open the Sunshine web UI (usually https://localhost:47990). If the page loads, the service is active. If not, restart the Sunshine service or application. Then check that Windows Firewall (or your Linux firewall) allows Sunshine—ports 47984-47990 TCP and 47998-48000 UDP. A blocked port will prevent Moonlight from seeing the host.

## Test Discovery Directly

On the Moonlight client, use the "Add Host" option and enter the host's IP address manually. If Moonlight connects and shows a pairing prompt, discovery via broadcast is the only issue—likely a router setting or VLAN separation. If it still fails, the problem is network reachability, not Moonlight itself.

## Verification Test

After any change, return to Moonlight's main screen and wait 10 seconds. The host should appear automatically. If it does, discovery is fixed. If not, try the manual IP method again to confirm whether the issue is broadcast-only.

## Rollback Note

If manual IP entry works but automatic discovery does not, revert any firewall or router changes you made and use manual IP as a stable workaround. For deeper diagnosis of this **sunshine moonlight not connecting** issue, [Ask for help](/#consult).
