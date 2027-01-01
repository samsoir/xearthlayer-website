---
title: "How It Works"
description: "What is inside a scenery tile, how XEarthLayer supplies each part of it, and how it stays ahead of your aircraft."
weight: 10
---

XEarthLayer uses a combination of technologies to stream satellite imagery directly into X-Plane, downloading only what you need, when you need it.

## The Problem

Traditional orthophoto scenery for X-Plane requires downloading entire regions upfront:

- **Hundreds of gigabytes** per continent, even if you only fly a few routes
- **Hours** of download and installation time before you can fly
- **Large disk space** requirements for scenery you may never use

## Anatomy of a Scenery Tile

X-Plane loads ortho scenery one 1°×1° tile at a time, and each tile is a set of files that work together. XEarthLayer handles each kind differently. Most of a tile ships in the package you install and is read straight from disk. The satellite imagery and the night lighting, the parts that make ortho scenery so large, are made on your machine when X-Plane asks for them.

![A scenery tile split into layers: the DSF, the terrain files, and the three resources they reference, with the ortho and night pipelines that make two of them](/images/docs/tile-anatomy.svg)

X-Plane sees all of it through one folder, `zzXEL_ortho`. It is a virtual filesystem that merges every installed package with any custom tile patches you have added, and patches take priority over package tiles. Only the three folders X-Plane needs are visible in it: `Earth nav data`, `terrain` and `textures`.

Overlays, the roads, forests and buildings drawn on top of the imagery, are not part of the tile shown here. They live in a separate `yzXEL_overlay` folder of ordinary files, and nothing in them is generated.

### DSF

The DSF describes the tile: its terrain mesh, which terrain type covers each part of it, and where everything sits. It ships in the package compressed with 7z, the same way Laminar compresses its own scenery, and X-Plane reads it compressed.

XEarthLayer never opens a DSF. It serves the bytes exactly as they are on disk.

### Terrain

Each `.ter` file describes one terrain type the DSF uses and names the textures to draw it with. Terrain files ship in the package and are read from disk. A tile can have thousands of them, so XEarthLayer looks each one up when X-Plane asks for it, rather than scanning them all at startup.

A terrain file references up to three resources:

- `BASE_TEX_NOWRAP` names the ortho texture. That file is not in the package. It is made when X-Plane asks for it.
- `BORDER_TEX` names the water mask, in terrain files along coastlines.
- `TEXTURE_LIT` names the night texture, in packages built for 0.5.0.

These lines are written when the package is built. XEarthLayer never edits a terrain file.

### Water Masks

Water masks blend the imagery into X-Plane's own water along coastlines. They ship as PNG images and are read from disk, with no pipeline of their own.

X-Plane first asks for a DDS version of each mask, and that name looks exactly like an ortho texture's. When the PNG exists, XEarthLayer turns the DDS request down, so X-Plane falls back to the real mask. Without that check, X-Plane would be handed satellite imagery where the sea should be.

### Ortho Textures

The satellite imagery is never shipped. When X-Plane asks for a texture, the ortho pipeline produces it:

1. **Memory, then DDS disk cache.** A finished texture is served straight back. The memory cache is a short-lived staging area, because X-Plane reads the same texture several times in quick succession. The DDS disk cache is what keeps textures between flights, so a second visit to the same place loads from disk instead of the network.
2. **Chunk disk cache.** Failing both, XEarthLayer looks for the source image chunks the texture is built from, so an interrupted texture only has to re-fetch the chunks that actually failed. Each imagery provider keeps its own chunks, so switching provider never mixes two providers' imagery in one texture.
3. **Download missing chunks.** Whatever is still missing comes from the imagery provider. Every provider but ArcGIS answers over HTTP/2 (Apple only from its own servers, not its fallback ones), so the requests travel on a handful of connections per server, up to 100 requests on each, instead of one connection per request; the dashboard's Provider line then reads, for example, `bing (http/2)`. For a texture X-Plane is waiting for, a chunk still downloading a third of the way to the texture's deadline gets a second request, and the first answer is used.
4. **Assemble.** 256 chunks, a 16×16 grid, make one 4096×4096 texture. On the CPU it is built a row of chunks at a time: each row is decoded, compressed and shrunk into the smaller levels before the next, so a texture being built holds about 16 MB instead of a whole 4096×4096 image. When X-Plane is waiting for a single texture and cores are idle, up to four of them help build it. A texture sent to a GPU is put together whole and handed over.
5. **Encode.** The texture is compressed to BC1 DDS by the encoder `texture.compressor` names: software (pure Rust), ISPC SIMD (the default, 5 to 10× faster), GPU compute shaders on a wgpu-compatible GPU, or `auto`, which sends each texture X-Plane is waiting for to the CPU or to one of XEarthLayer's GPUs, whichever is expected to finish it first, and prefetch textures to a GPU whenever one is ready.
6. **Cache and serve.** The texture is stored in the memory and DDS disk caches and returned to X-Plane.

With `auto`, XEarthLayer leaves the GPU X-Plane renders with alone unless you name it. Each GPU times two compression kernels at startup and keeps the faster, and `auto` keeps measuring the CPU and the GPUs as textures finish, so its choices follow X-Plane's load. With `gpu` or `auto`, a texture a GPU fails is built again on the CPU. A texture X-Plane is waiting for that has waited 2 seconds behind a late one goes to the CPU instead, and a GPU that misses three textures in a row (each over 2 seconds or failed), or spends 6 seconds on one, is taken out of use for the session, its waiting textures going to the CPU.

Every texture carries a **complete mipmap chain**, 13 levels for a 4096×4096 texture, down to a single pixel. X-Plane clamps its texture sampling at the last level a file declares, so a truncated chain leaves distant terrain undersampled rather than filtered. That shows up as regular banding along terrain contours at shallow viewing angles. Each level is averaged from the one above in linear light rather than from the stored pixel values, so distant towns, rock and coastlines keep the brightness they have up close instead of growing darker towards the horizon.

If a texture cannot be made, X-Plane gets a magenta placeholder rather than an error. A failed download shows up as a bright patch instead of stalling the simulator. A texture missing a chunk that failed (a timeout, a server error) is served but not cached, so the chunk is downloaded again next time. Over open water the provider often has no imagery at all; a texture missing only those chunks is as complete as it will ever be, so it is cached like a complete one.

| Cache | Default size |
|---|---|
| Memory | 512 MB |
| DDS disk | 60% of the disk cache |
| Chunk disk | 40% of the disk cache |

The disk cache is 20 GB by default. See the [configuration reference](../configuration/) to change any of these.

### Night Lighting

X-Plane lights its terrain at night through the terrain type, and ortho scenery replaces those terrain types with its own. Cities on ortho scenery used to go dark wherever autogen lights did not reach. Packages built for 0.5.0 carry a small night recipe for each tile: which Laminar urban and industrial terrain covers each part of it, and how bright the ground is at night according to NASA's Black Marble night lights.

When X-Plane asks for a `_LIT.dds` texture, the night pipeline produces it:

1. **Memory, then night disk cache.** A finished lit texture is served straight back.
2. **Read the tile's night recipe.** Recipes sit in the package but are hidden from X-Plane. Only XEarthLayer reads them.
3. **Lit art from your X-Plane.** The light patterns come from the lit textures in your own X-Plane installation. That art cannot be redistributed, so no package carries it.
4. **Roads from your scenery.** Motorways and main roads are read from the road overlays and airport packs X-Plane loads for the area, in your `scenery_packs.ini` order, and drawn as chains of street lamps. Global Scenery's own roads are not used, because X-Plane does not draw them where XEarthLayer serves the ground.
5. **Light texels by ground position.** Each texel is computed from its ground position alone, which is why neighbouring textures and different zoom levels agree at their edges.
6. **Encode with a distance fade.** The most detailed levels are left dark and the next two are dimmed, so as you close in the lit ground fades to a quarter of its light, then leaves the ground right around the aircraft to X-Plane's own 3D lights.
7. **Cache and serve.** The texture is stored in the night caches and returned to X-Plane.

The night pipeline runs on its own path, with its own small set of permits, so lit textures never queue behind ortho downloads. A lit texture is generated as soon as XEarthLayer has told X-Plane it has light, before X-Plane reads it, and that early work pauses while X-Plane is waiting for a scenery tile. Night lighting takes 15% of the memory cache (and keeps 256 MB on top of it when the memory cache is under about 1.7 GB), and its disk cache takes 5% of the disk cache budget before the rest is split. Each cached texture records a fingerprint of everything it was built from, so an X-Plane update, a brightness change or a change to the scenery packs that provide the roads regenerates it without a cache clear. Anything that goes wrong produces a dark texture, never an error. See [Night Lighting](../night-lighting/) for the settings.

## Prefetching

XEarthLayer reads your aircraft's position and heading, and X-Plane's frame rate, directly from X-Plane's built-in Web API, with no configuration. The API is versioned, and XEarthLayer uses v3, which X-Plane added in **12.4.0**. On an earlier sim the connection is never established: scenery still streams when X-Plane asks for it, but nothing is prefetched.

Prefetch runs in its own lane, with its own download, CPU and disk pools, so a prefetch backlog at a boundary crossing can never sit in front of a tile X-Plane is waiting for. While X-Plane waits on a tile, the lane admits no new work and finishes what it had started. It also watches how much memory is pinned by textures X-Plane currently has open and defers a cycle when that is high, so the busiest moment of a flight does not set the memory floor for the rest of it. The lane's capacity is a fraction of what X-Plane's own requests get, `prefetch.capacity_share`, 35% by default.

The prefetch system uses two strategies, selected automatically based on flight phase:

- **Ground** (ground speed < 40 kt): Loads a **ring of tiles** around the perimeter of X-Plane's already-loaded scenery area. Since the aircraft could taxi in any direction, the ring is symmetric — no heading bias.
- **Cruise** (airborne): Maintains a **sliding prefetch box** biased in the direction of travel. The box sizes itself to your speed, growing from 3.5° per axis at 40 kt or below to 7° per axis at 450 kt or above, so a fast jet looks further ahead than a light aircraft on approach. At its full extent it comfortably overlaps X-Plane's scenery window, so tiles are ready before the simulator crosses into the next region. The forward bias slides proportionally with heading — at cardinal headings the primary axis gets up to 80/20 bias, while at diagonals both axes share equal bias.

A brief **transition** phase bridges the two: when a takeoff is detected (ground speed exceeds 40 kt), prefetching is suppressed until the aircraft climbs 1,000 ft above the departure elevation (or a 90-second timeout elapses). This reserves system resources for X-Plane while it loads departure scenery. Once cruise is confirmed, prefetching ramps up gradually from 25% to full rate over 30 seconds to avoid flooding the pipeline.

Fully open, prefetch can cost X-Plane frames, so a **frame-rate governor** watches the simulator. When X-Plane runs below 30 fps for 2 seconds, it limits how fast prefetch tiles start to half the highest rate prefetch has kept up this session, then, every 2 seconds the frame rate stays low, to half the rate prefetch actually ran at, never below a tenth of that highest rate. Each 10 seconds X-Plane holds 30 fps raises the limit a step, until prefetch is open again. A simulator that stays below 30 fps for 30 seconds with prefetch held at its lowest, as in VR or heavy scenery, is running at a rate of its own, so from then on it is judged against that rate instead of 30 fps. The governor does nothing while X-Plane is paused, in replay or loading scenery, never slows the tiles X-Plane is waiting for, and has no setting. The dashboard's Prefetch line reads `Throttled (frame rate)` while it limits.

Before a flight, `xearthlayer run --airport <ICAO>` prewarms the cache around the departure airport. It prepares X-Plane's scenery window centred on the airport (3° of latitude by 3° of longitude at the equator, wider in longitude further from it), plus half a degree on every side: 5 by 6 one-degree tiles at KSFO. Prewarm runs in the prefetch lane, so the governor limits it too.

## Serving a Tile

On Linux, the kernel caps every FUSE read at 1 MiB regardless of how much the application asked for, so X-Plane reading one 11 MB texture arrives at XEarthLayer as a series of smaller ranged requests. On macOS, macFUSE serves generated textures through the kernel page cache instead, so XEarthLayer sees each texture's first read only.

Each request is answered with only the range asked for. Files served straight from an installed package read just that range from disk. A generated tile is resolved once when X-Plane opens the file and sliced for each read after that, and the tile data is shared from the cache to the kernel rather than copied along the way. Across a four-minute scene load this avoids roughly 24 GiB of pointless copying, which is memory bandwidth and CPU time returned to the simulator.
