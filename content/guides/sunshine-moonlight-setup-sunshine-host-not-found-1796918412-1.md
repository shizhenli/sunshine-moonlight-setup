---
title: "Moonlight Cannot Find Host: Check Sunshine Discovery Before Pairing"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to restore host discovery without changing your setup."
seo_title: "Moonlight Cannot Find Host: Sunshine Discovery Check"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these practical checks to restore host discovery without changing your setup."
keywords:
  - "sunshine host not found"
date: 2026-12-11T11:16:54+08:00
publishDate: 2026-12-11T11:16:54+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are at the Moonlight cannot find the host step, and pairing with Sunshine has not started yet.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Confirm the host is actually reachable
On the Sunshine host, open a terminal and run `ipconfig` (Windows) or `ip addr` (Linux). Note the LAN IPv4 address. On the Moonlight device, open a browser and enter `https://<host-ip>:47990`. If the Sunshine web UI loads, the host is reachable and the problem is discovery, not networking. If it times out, fix the network first: confirm both devices are on the same subnet and that the host firewall allows TCP 47989 and UDP 47998-48010.

## Check Sunshine's discovery state
On the host, open the Sunshine web UI and go to the Configuration page. Confirm the host is running and that no error banner is shown. Then check the Pairing tab: if a stale PIN or pending request is listed, remove it. Restart the Sunshine service, wait 30 seconds, and refresh Moonlight's host list. A host that appears after restart but disappears later points to a service or firewall issue, not a Moonlight bug.

## Add the host manually as a controlled test
In Moonlight, choose Add Host and enter the host IP address. If the manual entry connects and shows a pairing prompt, discovery is the only failure and the **sunshine host not found** message is a broadcast or mDNS problem. If manual entry also fails, return to the reachability check above before changing anything else.

## Verification test
Restart Moonlight, wait for the host list to populate, and confirm the Sunshine host appears without manual entry. Then start a pairing request and confirm the PIN prompt appears on the host. Both results together confirm discovery and pairing are restored.

## Rollback note
If a firewall or network change made things worse, revert that change and retest with the manual host entry. For guided diagnosis, [Ask for help](/#consult).
