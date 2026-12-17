---
title: "Moonlight Cannot Find the Host: Fix the Sunshine Discovery Step"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these controlled checks to restore host discovery and pairing."
seo_title: "Moonlight Cannot Find the Host: Fix Sunshine Discovery"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these controlled checks to restore host discovery and pairing."
keywords:
  - "sunshine host not found"
date: 2026-12-17T09:09:07+08:00
publishDate: 2026-12-17T09:09:07+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are at the Moonlight client, expecting to see your Sunshine host listed, but the screen shows no host or pairing fails. Here is a focused way to diagnose the discovery step.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check the Host Is Reachable

First, confirm Sunshine is running on the host machine. Open a browser on the host and go to https://localhost:47990. If the Sunshine web interface loads, the service is up. If not, start Sunshine and ensure it is not blocked by firewall rules. On the client, open a command prompt and run ping <host-ip>. A successful reply means basic network reachability is fine; a timeout points to network or firewall issues.

## Verify Discovery Settings

In Sunshine, open the web interface and check the Network tab. Ensure the correct network adapter is selected and that the port (default 47989) is open. On Moonlight, remove any stale host entries and try adding the host manually by IP address. If manual addition works but automatic discovery does not, the issue is likely broadcast or mDNS blocking. This is a common cause of **sunshine host not found** errors.

## Run a Verification Test

After adjusting settings, restart Sunshine and Moonlight. On Moonlight, refresh the host list. If the host appears, attempt pairing. A successful pairing prompt confirms discovery is restored. If the host still does not appear, try connecting via the manual IP entry again to isolate whether the problem is discovery or pairing.

## Rollback and Recovery

If changes make things worse, revert to the previous network adapter setting or re-enable any firewall rules you disabled. Restart both services. For persistent issues, [Ask for help](/#consult) with your logs and network details.
