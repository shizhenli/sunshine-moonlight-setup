---
title: "Sunshine Host Not Found: Diagnose Discovery Before Moonlight Pairing"
description: "Moonlight cannot find the host or pair with Sunshine? Follow these practical checks to diagnose the discovery step and restore the expected outcome."
seo_title: "Sunshine Host Not Found: Diagnose Discovery Before Moonlight Pairing"
seo_description: "Moonlight cannot find the host or pair with Sunshine? Follow these practical checks to diagnose the discovery step and restore the expected outcome."
keywords:
  - "sunshine host not found"
date: 2026-12-14T09:09:11+08:00
publishDate: 2026-12-14T09:09:11+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

## Troubleshooting

You are stuck at the Moonlight cannot find the host step, and pairing never starts. Before you change anything, confirm whether the problem is discovery or pairing. On the Sunshine host, open the web UI and verify it is running and reachable at its local address. If the page loads, Sunshine is alive; if not, restart the Sunshine service and retry. Next, check that the host and the Moonlight client are on the same subnet and that the host firewall allows Sunshine's ports. A quick result interpretation: if the host web UI loads from another device but Moonlight still shows no host, discovery traffic is being blocked rather than the service being down. Then, in Moonlight, use the manual add option and enter the host's IP address. If the host appears after manual entry, the automatic discovery broadcast is failing; if it still does not appear, the connection path itself is blocked. This is the practical **sunshine host not found** check that separates a discovery fault from a pairing fault. For a verification test, restart Sunshine, wait for it to finish starting, then refresh Moonlight's host list. A host entry appearing confirms discovery is restored. If it does not, temporarily disable the host firewall rule for Sunshine, test once, and re-enable it immediately; this tells you whether the rule is the cause without leaving the host exposed. As a rollback note, if manual entry or firewall changes make things worse, remove the manual host entry and restore the previous firewall rule before trying again. If these checks do not restore the host list, [Ask for help](/#consult) with your host OS, network layout, and the exact point where discovery stops.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
