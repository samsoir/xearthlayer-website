+++
title = 'XEarthLayer 0.5.2 released'
description = 'XEarthLayer 0.5.2 downloads imagery over HTTP/2 with far fewer connections, encodes on the CPU and your GPUs together, steps prefetch back when X-Plane drops below 30 fps, and shows fewer magenta tiles.'
date = 2027-01-01T12:00:00-08:00
author = 'XEarthLayer Team'
tags = ['release']
draft = true
+++

{{< lead >}}
XEarthLayer 0.5.2 is out. Imagery now downloads over HTTP/2, so home routers have a handful of connections to track instead of thousands. On a PC with more than one GPU, XEarthLayer can encode on the CPU and every GPU X-Plane is not using, each tile going to whichever finishes it first. Prefetch now steps back when X-Plane's frame rate drops, and you should see fewer magenta tiles.
{{< /lead >}}

XEarthLayer 0.5.2 is available from the [downloads page](/#download) or the [GitHub release](https://github.com/samsoir/xearthlayer/releases/tag/v0.5.2).

## Far fewer connections

Each texture XEarthLayer builds is put together from 256 images, and over HTTP/1.1 every image in flight needed a connection of its own. At the default setting that meant about 2,000 connections to a single imagery server, more than some home routers can track. When their connection table fills, they drop the whole household off the internet.

Bing, Google, GO2, Mapbox, USGS and Apple all speak HTTP/2, which carries up to 100 requests on one connection. XEarthLayer now uses it wherever the server offers it, and at the default setting opens at most 16 connections per server. ArcGIS, still on HTTP/1.1, keeps the existing limits. Connections still being opened now count against the limit too, and are given up after 5 seconds. The dashboard's Provider line reads `bing (http/2)` while your provider answers over HTTP/2.

If your network still drops out, `network.connections` has a new level. `high`, the default, opens a little fewer than before, the new `medium` half of `max`, and `low` a quarter. The [network help article](/docs/faq/#my-router-or-network-drops-out-while-xearthlayer-is-running) explains how to tell when the router is the problem and which level to choose. Our thanks to [@Fshrink](https://github.com/Fshrink), whose flight logs and test runs shaped the new levels.

## The CPU and your GPUs, together

Set `texture.compressor = auto` and each tile X-Plane is waiting for goes to the CPU or to one of XEarthLayer's GPUs, whichever is expected to finish it first. XEarthLayer measures them at startup and keeps measuring as tiles finish, so the choice follows X-Plane's load, the temperature and the driver. Prefetch tiles go to a GPU whenever one is ready. On a small integrated GPU at EDDK, sending tiles to the CPU when the GPU was busy halved X-Plane's median wait for a tile, from 319 ms to 161 ms.

A new `[gpu]` section names the GPU X-Plane renders with and the GPUs XEarthLayer may use, so a PC with several GPUs can encode on all of them and leave X-Plane's alone. Run `xearthlayer config gpu` and it lists your GPUs and asks. Each GPU tries two compression kernels at startup and keeps the faster one for its driver. A GPU that fails, or gets stuck in its driver, is taken out of use and its tiles are encoded on the CPU.

`ispc` stays the default. To try `auto` for one session:

{{< code lang="bash" copy="true" >}}
xearthlayer run --compressor auto
{{< /code >}}

On a Mac, `auto` encodes on the CPU, because Apple Silicon's one GPU is the one X-Plane renders with. The [configuration guide](/docs/configuration/#dds-encoding) describes the settings. Our thanks to [@mmaechtel](https://github.com/mmaechtel), who wrote the overflow to the CPU that `auto` builds on, and wrote and measured XEarthLayer's own GPU compression kernel.

## Prefetch steps back below 30 fps

With nothing holding it back, prefetch could cost up to 10 fps. When X-Plane runs below 30 fps for two seconds, XEarthLayer now slows prefetch down, further every two seconds the frame rate stays low, and opens it up again a step every ten seconds X-Plane holds 30 fps. A simulator that never reaches 30 fps, in VR or with heavy scenery, is judged against its own frame rate instead. The tiles X-Plane is waiting for are never slowed, and there is nothing to set.

The dashboard has a new Processors pane to watch it by. It has a line for the CPU and each GPU, with its load split between the tiles X-Plane is waiting for and prefetch, and the governor's light beside them. While it is holding prefetch back, the Prefetch line reads `Throttled (frame rate)`.

## Fewer magenta tiles

- An image still downloading a third of the way to its tile's deadline gets a second request, and the first answer is used. On a degraded line, one stalled image used to turn its whole tile magenta.
- A tile the GPU fails is built again on the CPU instead of reaching X-Plane magenta.
- A tile over open water, where the provider has no imagery, is now cached instead of being built again every time X-Plane reads it.

The Scenery System pane's error rate also means what it says now: the share of X-Plane's tile requests that did not get a usable tile. On one scene load where less than 1% of tiles came back incomplete, it used to read over 70%.

## Also in this release

- `xearthlayer run --airport` now prepares X-Plane's whole startup area around the airport, plus half a degree on every side. At KSFO, about 520 tiles used to download while the simulator waited.
- If the simulator stopped sending telemetry for a few seconds just after takeoff, prefetch stayed off for the rest of the flight. It now comes back. Found, diagnosed and fixed by [@mmaechtel](https://github.com/mmaechtel).
- With `ispc`, a tile being built holds about 16 MB of memory instead of about 75, and when X-Plane waits for a single tile, idle cores help build it.
- Apple downloads no longer fail together every half hour, and Apple imagery now comes from Apple's own satellite servers.
- Keys and tokens no longer appear in the flight log, the file you attach to bug reports.
- A package cancelled as its download finishes is no longer installed.

## Upgrading

Coming from 0.5.1, your configuration, packages and cache carry over, and your configuration loads unchanged. Install 0.5.2, then bring your configuration up to date:

{{< code lang="bash" copy="true" >}}
xearthlayer config upgrade
{{< /code >}}

It moves the GPU setting into the new `[gpu]` section and removes three settings that no longer do anything. Two things to check:

- **`network.connections` opens fewer connections at the same level.** If you chose `low` for 0.5.1, it now opens far fewer. Choose `max` for at least as many as 0.5.1 opened.
- **With two GPUs or more**, run `xearthlayer config gpu` to tell XEarthLayer which one X-Plane renders with.

See [Getting Started](/docs/getting-started/#from-051) for the details. Coming from 0.5.0 or older, follow the [0.5.1 upgrade steps](/news/xearthlayer-0-5-1-released/#upgrading) first.

The [CHANGELOG](https://github.com/samsoir/xearthlayer/blob/main/CHANGELOG.md) has the full list of what changed, and bug reports are welcome on [GitHub](https://github.com/samsoir/xearthlayer/issues).

## Credits

Thank you to everyone who contributed to 0.5.2:

- [@mmaechtel](https://github.com/mmaechtel) wrote the overflow to the CPU that `auto` builds on, wrote and measured XEarthLayer's own GPU compression kernel, made the smaller texture levels faster to build, sent the log that showed stalled downloads turning tiles magenta, and found and fixed prefetch staying off after a freeze on takeoff.
- [@Fshrink](https://github.com/Fshrink) sent the flight logs and ran the tests behind the new connection levels, and flew the release candidates on them.
- Everyone who flew the alpha and the release candidates and told us how it went.

Night lighting is generated from NASA's VIIRS nighttime lights:

NASA VIIRS Land Science Investigator-led Processing System. (2025). *VIIRS/JPSS1 Lunar BRDF-Adjusted Nighttime Lights Yearly L3 Global 15 arc second Linear Lat Lon Grid* [Dataset](https://doi.org/10.5067/VIIRS/VJ146A4.002). NASA Level 1 and Atmosphere Archive and Distribution System Distributed Active Archive Center. Date Accessed: 2026-10-16
