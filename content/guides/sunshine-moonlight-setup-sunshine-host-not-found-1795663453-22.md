---
title: "Sunshine Host Not Found: Why Moonlight Can't See Your PC and How to Fix It"
description: "Moonlight can't find your Sunshine host? Follow these practical checks to diagnose discovery, pairing, and network issues step by step."
seo_title: "Sunshine Host Not Found: Fix Moonlight Discovery"
seo_description: "Moonlight can't find your Sunshine host? Follow these practical checks to diagnose discovery, pairing, and network issues step by step."
keywords:
  - "sunshine host not found"
date: 2026-12-05T09:08:45+08:00
publishDate: 2026-12-05T09:08:45+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You're at the Moonlight client, trying to connect to your Sunshine host, but the host list stays empty or pairing fails—this guide walks you through a controlled diagnosis to get Moonlight seeing your host again.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")

## Check the Basics First

Confirm Sunshine is actually running on the host machine. On Windows, look for the Sunshine tray icon; on Linux, check that the service is active. If it's not running, start it and wait 10 seconds. Next, verify both devices are on the same local network—same subnet, no guest Wi-Fi isolation. A quick test: ping the host's IP from the client device. If ping fails, the problem is network-level, not Sunshine.

## Verify Ports and Firewall

Sunshine uses specific ports for discovery and streaming. On the host, ensure your firewall allows Sunshine through. Temporarily disable the firewall for 30 seconds and refresh Moonlight. If the host appears, re-enable the firewall and add an explicit inbound rule for Sunshine. This confirms a firewall block without leaving your system exposed.

## Confirm the Host Is Advertising

Open Sunshine's web UI (usually https://localhost:47990) and check the status page. If it shows the host as active, Moonlight should discover it. If not, restart the Sunshine service. A common cause of **sunshine host not found** is a stale service state after a network change—restarting clears it.

## Verification Test

After these steps, refresh Moonlight's host list. The host should appear within 10 seconds. Try pairing; if a PIN prompt appears, discovery is working. If the list is still empty, manually add the host by IP in Moonlight to isolate discovery from connectivity.

## Rollback and Recovery

If changes make things worse, revert firewall rules and restart both Sunshine and Moonlight. If the host still doesn't appear, [ask for help](/#consult) with your network details and Sunshine logs.
