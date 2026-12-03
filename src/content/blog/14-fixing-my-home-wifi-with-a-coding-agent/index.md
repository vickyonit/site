---
title: "My Wi‑Fi was slow 15 feet from the router. Here is what actually fixed it."
description: "How I went from about 20 Mbps to about 180 Mbps at home on an Airtel fibre router, by measuring first, fixing two hidden settings, getting off a crowded channel and pairing the mesh units I already had."
date: "2026-12-03"
---
My desk is maybe 10 to 15 feet from the router. One wall in between. That should be nothing.

And yet calls kept freezing. My face would lock up mid sentence, someone would say "you cut out, can you repeat that", and I would repeat it, and it would happen again. Pages hung for a second before loading. Uploading anything felt like pushing it through a straw.

My first instinct was the usual: blame Airtel, restart the router, maybe buy a new one. Instead I sat down with a coding agent in my terminal and treated it like any other bug. Measure, form a hypothesis, change one thing, measure again.

This is what we found.

## Measure before touching anything

Before opening a single settings page, the agent read what my Mac could already see about the connection. macOS will tell you a lot if you ask it:

```
system_profiler SPAirPortDataType
```

Three numbers mattered:

- Signal: −75 dBm
- Noise: −85 dBm
- Link rate: 40 Mbps

The signal number alone looks only mildly bad. The problem is the gap between signal and noise. You want 25 dB or more. I had 10. My laptop was hearing the router, but only just above the background hiss, so it had dropped to one of the slowest, most careful ways of talking.

The same scan listed every network around me and the channel each was on. That turned out to be the most useful part.

## The neighbour on my channel

My router was on 5 GHz, channel 157, 80 MHz wide. An 80 MHz channel is really a block of four smaller channels, and 157 sits in the same block as 149.

A neighbour's network was on 149, also 80 MHz. At my desk, their router was louder than mine.

So it was not just distance. I was sharing a lane with someone who was shouting.

The other common block, channels 36 to 48, had four or five neighbours on it. The block from 52 to 64 had nobody.

## Two settings that were quietly capping everything

Then the router admin page. My router is an Airtel AOT‑4221SR, the box that is also the fibre modem.

On both the 2.4 GHz and 5 GHz pages, two settings jumped out:

1. **WMM was turned off.** WMM sounds like an optional quality of service feature. It is not optional in practice. Without it, 802.11n and 802.11ac fall back to old 54 Mbps rates.
2. **Encryption allowed TKIP** (WPA/WPA2 with TKIP/AES). TKIP is the old cipher, and it has the same effect: it forces the old slow rates.

Either one alone would have capped me. I had both.

We turned WMM on, set security to WPA2 with AES only, and widened 5 GHz from 20/40 MHz to 20/40/80 MHz. Transmit power was already at 100%.

After that, noise dropped and the link rate went up from 40 to 65 Mbps. The real speed test still said about 20 Mbps down. Better plumbing, same crowded lane.

## The channel I was not allowed to pick

The obvious fix was to move off 157. The router had other ideas. The channel dropdown was greyed out and stuck on "auto". Airtel locks it.

The list behind the dropdown still had every channel in it though. The field was only disabled in the page itself. Unlocking it in the browser, picking channel 52 and pressing the router's own Save button worked.

To be clear, this is not modifying firmware or anything clever. It is sending a normal setting through the router's own form. It is also easily undone, and Airtel can reset it remotely whenever they like. When I asked whether we could just flash custom firmware to unlock everything, the answer was a firm no: this box is also my fibre modem, there is no trustworthy firmware for it, and a bad flash means no internet until Airtel replaces it. Fair.

Channel 52 is in the band that is shared with radar, so after switching the router has to listen for about a minute before it is allowed to broadcast. My Wi‑Fi vanished, so I switched my laptop to my phone's hotspot. When I came back, the laptop was on channel 52 and the speed test said this:

| | Channel 157 | Channel 52 |
|---|---|---|
| Download | 19.6 Mbps | 182.9 Mbps |
| Upload | 25.7 Mbps | 39.7 Mbps |
| Idle latency | 97 ms | 58 ms |

Nine times faster on download, without moving anything. The signal was exactly as weak as before. It was the same distance and the same wall. It just was not fighting anyone anymore.

Upload was still poor though. The router could barely hear my laptop.

## The mesh units sitting in a box

Here is the embarrassing part. Airtel had given me mesh units. I had even plugged one in, right next to my laptop.

That is the wrong place. A mesh unit has to receive the signal from the router before it can pass it on. Next to my laptop, it was getting the same weak signal I was. Worse, when we checked the router, the mesh was not acting as a mesh at all. It had joined my Wi‑Fi as an ordinary device, like a phone.

Pairing it with WPS did not work either. Both lights blinked, and nothing happened.

The reason turned out to be the fix I was so pleased with. The mesh units could not use channel 52, the radar shared range. They could not even see the router's 5 GHz network, and Airtel's mesh uses 5 GHz to connect back to the router.

So the choice was: keep the empty channel and no mesh, or use a busier channel and get the mesh working. There is no channel without neighbours outside that radar range, except 165, which only allows a narrow 20 MHz.

I picked channel 36. Its neighbours are a bit weaker at my desk than the loud one on 149. More importantly, a strong signal from a nearby mesh unit matters more than an empty channel.

The moment the router moved to 36, the mesh paired.

## The second one needed a reset

I had a second mesh unit for another room. It powered on, the router could see it, but it never joined as a mesh. Its light stayed blue while the router and first mesh showed white. WPS did nothing, even right next to the router.

A factory reset fixed it. Hold the pinhole for about 10 seconds, wait for it to restart, press WPS on the mesh, then on the router. A few minutes later the router listed it as a mesh access point and the light went white.

Then I unplugged it, carried it into the other room and plugged it in again. It remembers the pairing.

## Where I ended up

| | Before | After |
|---|---|---|
| My room, download | 19.6 Mbps | ~150 Mbps |
| My room, upload | 25.7 Mbps | ~110 to 130 Mbps |
| Other room, download | 82.5 Mbps (before mesh 2) | 183.5 Mbps |
| Other room, upload | 59.5 Mbps (before mesh 2) | 148.0 Mbps |
| Signal at the laptop | −75 dBm | −22 to −44 dBm |

Frozen calls were the whole reason I started. With this much headroom, they should be a thing of the past.

## What I would tell myself at the start

- **Measure first.** Signal minus noise tells you more than signal alone. Your laptop already knows which channel your neighbours are on.
- **Check WMM and TKIP.** If WMM is off or TKIP is allowed, modern Wi‑Fi is capped at 54 Mbps. Default ISP setups get this wrong more often than you would think.
- **Distance was not my main problem.** A neighbour on the same channel was. Changing channel gave me nine times the speed without moving anything.
- **A mesh unit goes halfway, not next to you.** It can only pass on what it receives.
- **Empty channels are not free.** The radar shared ones were empty for a reason, and some devices cannot use them.
- **If a mesh will not pair, reset it** before you spend an evening pressing WPS buttons.
- **Change the router's admin password.** Mine was still the default. That one is on my list for today.

What I liked most about doing this with an agent was not that it knew some secret router setting. It was the discipline. It took a measurement before every change, made one change, and measured again. That is exactly what I skip when I am frustrated and just want my call to stop freezing.
