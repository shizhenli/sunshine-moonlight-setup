---
title: "Moonlight Shows No Host: Fix Sunshine Discovery Before Pairing"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these exact checks to diagnose the discovery step and restore the connection."
seo_title: "Moonlight Shows No Host: Fix Sunshine Discovery Before Pairing"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these exact checks to diagnose the discovery step and restore the connection."
keywords:
  - "sunshine moonlight not connecting"
date: 2026-11-28T21:52:57+08:00
publishDate: 2026-11-28T21:52:57+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're running Sunshine on your host and Moonlight on your client, but Moonlight can't find the host or pair with it, and you're stuck before any controlled diagnosis. This is a common **sunshine moonlight not connecting** issue, and the fix starts with the discovery step.

## Check the Host's Network Visibility

First, confirm both devices are on the same local network. On the host, open a terminal and run `ipconfig` (Windows) or `ip addr` (Linux) to note the host's IP address. Then, on the client, try to ping that IP. If the ping fails, the devices aren't reachable—check that both are on the same subnet and that no guest network isolation is active. If the ping succeeds, proceed.

## Verify Sunshine Is Listening

On the host, open Sunshine's web UI (usually https://localhost:47990). Ensure the service is running and that the "Enable" toggle is on. Check the "Network" tab: the port should be 47989 (HTTP) or 47984 (HTTPS). If Sunshine isn't listening, restart the service. A successful result shows the web UI loading and the port listed as open.

## Test Pairing Manually

In Moonlight, select "Add Host" and enter the host's IP manually instead of relying on auto-discovery. If the host appears, discovery is the only failure—likely a firewall blocking mDNS. Allow Sunshine through the host firewall for both private and public networks.

## Verification Test

After these changes, restart Moonlight and refresh the host list. The host should appear within 10 seconds. If it does, pair and start a stream to confirm. If it still doesn't appear, the issue is deeper—possibly a router blocking multicast.

## Rollback Note

If manual IP entry works but auto-discovery doesn't, you can keep using manual entry as a temporary workaround. Revert any firewall changes if they cause other network problems.

If you're still stuck, [ask for help](/#consult) for a guided diagnosis.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
