---
title: "Moonlight Can't Find Sunshine Host: Check the Discovery Path"
description: "Moonlight shows no host or won't pair with Sunshine? Follow these checks to fix the discovery step before pairing."
seo_title: "Moonlight Can't Find Sunshine Host: Check the Discovery Path"
seo_description: "Moonlight shows no host or won't pair with Sunshine? Follow these checks to fix the discovery step before pairing."
keywords:
  - "sunshine moonlight not connecting"
date: 2026-12-02T09:08:42+08:00
publishDate: 2026-12-02T09:08:42+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're running Sunshine on your host PC and Moonlight on your client, but Moonlight sits at the "cannot find host" step and never offers a pairing prompt.

## Confirm both devices are on the same network
On the Sunshine host, open a terminal and run `ipconfig` (Windows) or `ip addr` (Linux). Note the IPv4 address and subnet mask. On the Moonlight client, check its IP the same way. If the first three octets differ (for example, 192.168.1.x versus 192.168.0.x), they are on separate subnets and discovery will fail. Move the client to the host's network or fix the router's segmentation.

## Check Sunshine is listening
On the host, run `netstat -ano | findstr :47989` (Windows) or `ss -tuln | grep 47989` (Linux). A line showing LISTEN on 0.0.0.0:47989 means Sunshine is reachable. No line means the service is stopped or bound to localhost only. Restart the Sunshine service and recheck.

## Test direct reachability
From the Moonlight client, ping the host's IPv4 address. Replies confirm basic routing. If ping fails, a firewall on the host or router is blocking traffic. Allow Sunshine through the host firewall for both private and public profiles, then retry.

## Verification test
In Moonlight, choose "Add Host" and enter the host's IP manually. If the host appears and a PIN prompt shows, discovery is fixed; complete pairing. If it still fails, the block is network-level, not the client.

## Rollback note
If manual IP entry works but automatic discovery does not, revert any recent router or firewall changes you made during these steps before continuing, so you don't stack fixes.

If the host still never appears, this is a **sunshine moonlight not connecting** case that needs a controlled diagnosis rather than more guessing.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

[Ask for help](/#consult) with your netstat output and both IP addresses ready.
