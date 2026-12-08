+++
title = 'XEarthLayer 0.5.1 released'
description = 'No more kernel extension on the Mac. XEarthLayer 0.5.1 lights motorways and main roads at night, makes cities whiter, adds a network setting for home routers, keeps distant scenery bright, doubles the speed of the GPU encoder and moves to the GPL.'
date = 2026-12-04T13:00:00-08:00
author = 'XEarthLayer Team'
tags = ['release']
draft = false
+++

![XEarthLayer 0.5.1 night lighting looking down on the San Francisco Bay Area over Oakland, California](/images/news/0.5.1-night-lights.png)

{{< lead >}}
XEarthLayer 0.5.1 is officially out. The macOS version no longer needs macFUSE's kernel extension, so there is no Recovery step or reducing of your Mac's security. At night, motorways and main roads now carry street lamps and cities are lit a whiter, more natural light. There are also changes to how distant scenery draws to keep its brightness, and a GPU encoder about twice as fast.
{{< /lead >}}

XEarthLayer 0.5.1 is available from the [downloads page](/#download) or the [GitHub release](https://github.com/samsoir/xearthlayer/releases/tag/v0.5.1).

## No more kernel extension on the Mac

Until now, setting up XEarthLayer on an Apple Silicon Mac meant booting into Recovery, lowering the Mac's security and approving macFUSE's kernel extension. XEarthLayer now mounts its scenery through macFUSE's FSKit backend, which needs no kernel extension at all.

You install macFUSE and turn on **macFUSE (local)** once, under System Settings → General → Login Items & Extensions → File System Extensions. XEarthLayer 0.5.1 needs macOS 15.4 or later and macFUSE 5.3.3 or later. If X-Plane lives on an external drive, there are two more steps, and XEarthLayer checks the drive's ownership setting at startup and prints the command that fixes it.

`xearthlayer diagnostics` now has a macFUSE section that shows the installed version and whether XEarthLayer's volume is mounted, which is the first thing to include if you report a problem on a Mac.

The [macOS guide](/docs/macos/#installing-macfuse) walks through each step. Our thanks to [@zodiac1214](https://github.com/zodiac1214), who built and flew the first FSKit mount and found the step external drives need.

## Roads and whiter cities at night

Night lighting now draws chains of street lamps along motorways and main roads, the roads X-Plane itself lines with lamps. They are read from the road overlays and airport packs X-Plane loads for each area, in your `scenery_packs.ini` order, so they follow the roads the simulator actually shows. X-World Pro's roads are lit, as are those of other road overlays. In towns the lamps sit on top of the city light, and between towns they stay faint. An area with no road overlay has no road lights, just as it has no roads in the simulator.

Cities look closer to what you see from an airliner. Most neighbourhoods are now lit a warm neutral LED white, residential streets most of all, and the districts that remain sodium are a softer amber. Distant towns keep their light and colour instead of fading to orange. Close to the aircraft, the lit layer fades to a quarter of its light and then hands the ground beneath you to X-Plane's own 3D lights.

Night textures are also generated in about half the time and are ready sooner during a scene load. See the [night lighting guide](/docs/night-lighting/#road-lights) for how road lights work.

## Sharper distant scenery

X-Plane draws distant terrain with smaller versions of each texture, and each was built by averaging the stored pixel values, which are not proportional to light. Every smaller version came out a little darker than the one above it, most of all in towns, on rock and along coasts. On 40 tiles of the San Francisco Bay Area, an eighth of the light was gone by the eighth level.

They are now averaged as light, so distant towns, hills and coastlines keep the brightness and detail they have up close. Forests, fields and water look as before. Our thanks to [@mmaechtel](https://github.com/mmaechtel), who measured the loss, wrote the fix and made it fast.

## A faster GPU encoder

If you encode on a second GPU with `texture.compressor = gpu`, the encoder is about twice as fast. The GPU now builds each tile's smaller levels itself and takes a whole tile in one step. On the laptop it was measured on, a tile X-Plane is waiting for is ready in about 9 ms instead of 17. Tiles X-Plane is waiting for no longer queue behind prefetch, and if the GPU fails mid-flight XEarthLayer carries on with the CPU encoder and says so on the dashboard.

## Also in this release

- `xearthlayer cache clear` deletes only the cache, never the scenery indexes or a package being installed.
- `xearthlayer run --no-cache` and `--no-prefetch` now do what they say.
- A bad answer from an imagery server no longer leaves a magenta square on a tile for good.
- An error XEarthLayer recovers from no longer takes the scenery away from X-Plane.
- `xearthlayer run --airport` now prepares the tiles along the edge of its area too.
- The `.deb` package installs on Ubuntu 26.04 and Debian 13.
- BC3 texture compression, which never produced usable scenery, is gone, along with `texture.format` and `run --dds-format`.

## Upgrading

Coming from 0.5.0, your configuration, packages and cache carry over. Install 0.5.1, then bring your configuration up to date:

{{< code lang="bash" copy="true" >}}
xearthlayer config upgrade
{{< /code >}}

On a Mac, turn on **macFUSE (local)** as described above, even if you approved the kernel extension for 0.5.0. Approving the kernel extension did not turn the file system extension on.

The first start downloads some imagery again, because each imagery provider now keeps its own, and night lighting saved by 0.5.0 is generated again the first time it is needed. Tiles already in your cache keep their older, darker distant levels until they are replaced. See [Getting Started](/docs/getting-started/#from-050) for the details.

Coming from 0.4.x, follow the [0.5.0 upgrade steps](/news/xearthlayer-0-5-0-released/#upgrading) first: the rebuilt world replaces the old scenery.

The [CHANGELOG](https://github.com/samsoir/xearthlayer/blob/main/CHANGELOG.md) has the full list of what changed, and bug reports are welcome on [GitHub](https://github.com/samsoir/xearthlayer/issues).

## Credits

Night lighting is generated from NASA's VIIRS nighttime lights:

NASA VIIRS Land Science Investigator-led Processing System. (2025). *VIIRS/JPSS1 Lunar BRDF-Adjusted Nighttime Lights Yearly L3 Global 15 arc second Linear Lat Lon Grid* [Dataset](https://doi.org/10.5067/VIIRS/VJ146A4.002). NASA Level 1 and Atmosphere Archive and Distribution System Distributed Active Archive Center. Date Accessed: 2026-10-16
