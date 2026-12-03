---
title: "WiFi Doctor"
description: "A free Mac menu bar app that tells you in plain words why your Wi‑Fi is slow, and walks you through fixing it."
date: "Dec 03 2026"
demoURL: "https://vickyonit.github.io/wifi-doctor/"
repoURL: "https://github.com/vickyonit/wifi-doctor"
---

![WiFi Doctor showing that a nearby network is crowding a slow connection](/projects/wifi-doctor-overview.png)

My Wi‑Fi was slow fifteen feet from the router. Fixing it took an evening of signal readings, channel maps and router settings, and it went from about 20 Mbps to about 180 Mbps without buying anything. I wrote up [how that went](/blog/14-fixing-my-home-wifi-with-a-coding-agent/). WiFi Doctor is that evening turned into an app, so the next person doesn't need one.

It lives in the menu bar. Click it and the first thing you see is whether your Wi‑Fi is OK and the one thing to fix first, not a wall of numbers.

## What it finds

- A neighbour's network on your channel, louder than you'd like
- A weak signal where you actually sit
- Old WPA/TKIP security, which quietly caps Wi‑Fi at 54 Mbps
- A link stuck at 54 Mbps on a good signal (WMM switched off)
- Being on 2.4 GHz when 5 GHz would be several times faster

## How it helps you fix it

**Fix This** opens numbered steps written for people, not network engineers. One button opens your router's settings. **Check Again** measures once more and shows before and after, so you know whether the change worked.

![Step-by-step guide to move to a quieter channel](/projects/wifi-doctor-fix.png)

The channel advice knows about wide 80 and 160 MHz channels, and warns about radar‑shared channels, which some mesh units can't use. That one bit me: moving to channel 52 knocked my mesh units offline.

There's a [how‑to guide for each problem](https://vickyonit.github.io/wifi-doctor/guides.html), with screenshots.

## Private by design

Readings and speed test history stay on your Mac. The speed test is the one built into macOS. It never changes router settings itself; it tells you what to change.

## Built with

Swift, SwiftUI and CoreWLAN, as a Swift package built with only the command‑line tools. The diagnosis and channel rules live in a pure core module, checked offline against the real readings from my own slow connection, each fix along the way, and the final mesh setup.

Open source under the Apache 2.0 licence, for macOS 14 or later on Apple silicon and Intel. [Download it from GitHub](https://github.com/vickyonit/wifi-doctor/releases/latest).
