---
title: "Moonlight Can't Find Sunshine Host: Fix Discovery Before Pairing"
description: "Moonlight shows no host or cannot pair with Sunshine? Follow these checks to isolate discovery failures and restore the host list."
seo_title: "Moonlight Can't Find Sunshine Host: Fix Discovery Before Pairing"
seo_description: "Moonlight shows no host or cannot pair with Sunshine? Follow these checks to isolate discovery failures and restore the host list."
keywords:
  - "sunshine host not found"
date: 2026-11-28T22:20:48+08:00
publishDate: 2026-11-28T22:20:48+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

You are at the Moonlight client, expecting to see your Sunshine host listed, but the host list is empty or pairing fails before you can diagnose further.

## Confirm Both Devices Are on the Same Network

Open the network settings on the Sunshine host and the Moonlight client. Verify both are connected to the same subnet (for example, both on 192.168.1.x). If one is on a guest network or a different VLAN, discovery will not work. Result interpretation: if the subnets differ, move one device to the correct network and retry.

## Check Sunshine's Host Discovery Setting

On the Sunshine host, open the web UI and go to the Configuration page. Confirm that the network adapter selected matches the active connection. If multiple adapters exist, choose the one carrying your LAN traffic. Save and restart Sunshine. Result interpretation: after restart, Moonlight should repopulate the host list within 30 seconds.

## Verify Firewall and Port Access

On the host, ensure the firewall allows Sunshine's discovery and streaming ports. Temporarily disable the firewall for a single test, then re-enable it. If Moonlight finds the host with the firewall off, add explicit inbound rules for Sunshine. Result interpretation: a host that appears only with the firewall disabled confirms a rule is blocking discovery.

## Run the Verification Test

Restart both Sunshine and Moonlight. On Moonlight, refresh the host list. If the host appears, attempt pairing. If it still does not appear, manually add the host by IP address in Moonlight. Result interpretation: manual IP entry working while automatic discovery fails points to a local network broadcast issue, not a Sunshine failure.

## Rollback and Recovery

If changes to adapter selection or firewall rules break streaming, revert to the previous adapter and re-enable the original firewall profile. Keep a note of the working configuration before further edits. For persistent **sunshine host not found** cases, [ask for help](/#consult) with your network details and Sunshine logs.

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
