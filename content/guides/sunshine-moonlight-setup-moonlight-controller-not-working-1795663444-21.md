---
title: "Moonlight Controller Not Working in Stream: Check Input Delivery"
description: "Troubleshoot Moonlight controller not working in stream when the host runs but input doesn't reach it. Step-by-step checks and a verification test."
seo_title: "Moonlight Controller Not Working in Stream: Fix Input Delivery"
seo_description: "Troubleshoot Moonlight controller not working in stream when the host runs but input doesn't reach it. Step-by-step checks and a verification test."
keywords:
  - "moonlight controller not working"
date: 2026-12-04T11:08:45+08:00
publishDate: 2026-12-04T11:08:45+08:00
draft: false
categories:
  - "Game Streaming"
category_slug: "game-streaming"
---

## Troubleshooting

You're streaming from Sunshine to Moonlight, the video plays fine, but your controller presses never reach the host. Let's isolate where input delivery breaks. First, confirm the controller is detected by Moonlight itself: open Moonlight's settings and check the input device list. If it's absent there, the problem is local—reconnect the controller, try a different USB port, and on Windows ensure it's not in a restricted mode. If it appears in Moonlight but not in Sunshine, the issue is on the host side. On the Sunshine host, open the web UI and check the Input section. Make sure the correct controller type is enabled and that no other input device is capturing it. A common cause is a second controller or virtual device grabbing input; disable extras. Next, verify the stream is using the right input mode: in Moonlight's stream settings, toggle between gamepad and auto. Then run a verification test: on the host, open a gamepad tester or the Sunshine input log, press buttons on the controller, and watch for events. If events appear, input delivery works; if not, the host isn't receiving them. As a rollback, revert any recent changes to Sunshine's input settings or Moonlight's controller configuration, and restart both apps. If the controller still doesn't work in stream, the **moonlight controller not working** issue often comes down to a mismatch between the host's input backend and the client's reported device. For deeper diagnosis, [ask for help](/#consult).

![A Windows gaming PC with Sunshine and a Moonlight client showing stream settings](/images/service-detail-960.webp "Sunshine host and Moonlight client test")
