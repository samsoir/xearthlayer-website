---
title: "Configuration"
description: "Configure imagery providers, caching behaviour, and performance settings."
weight: 30
---

XEarthLayer is configured through an INI file, `config.ini`, in its configuration directory: `~/.config/xearthlayer/` on Linux (`~/Library/Application Support/XEarthLayer/` on macOS). `xearthlayer config path` prints the file in use. This page covers the essential settings to get flying, followed by advanced tuning sections for users who want more control.

## Getting Started with Configuration

{{< callout type="tip" >}}
The easiest way to configure XEarthLayer is with the **setup wizard**: run `xearthlayer setup` and it will auto-detect your X-Plane installation, system hardware, and recommend optimal settings. See [Getting Started](../getting-started/) for a walkthrough.
{{< /callout >}}

If you prefer manual configuration, create the default config file with:

{{< code lang="bash" copy="true" >}}
xearthlayer init
{{< /code >}}

XEarthLayer keeps its files in four places. Every one of them is a default that a setting below can override.

{{< paths >}}

See [Where XEarthLayer Keeps Its Files](../directory-layout/) for what moved in 0.5.0 and what the migration does.

See [CLI Reference](/docs/cli-reference/) for commands to view and modify configuration settings from the terminal.

## Minimum Settings

These four sections are all you need to configure before your first flight.

### X-Plane Scenery Directory

Tell XEarthLayer where your X-Plane Custom Scenery folder is. If left empty, it auto-detects from `~/.x-plane/x-plane_install_12.txt`.

{{< code lang="ini" copy="true" >}}
[xplane]
scenery_dir = /home/user/X-Plane 12/Custom Scenery
{{< /code >}}

### Imagery Provider

Choose which satellite imagery source to use.

{{< code lang="ini" copy="true" >}}
[provider]
type = bing
{{< /code >}}

| Provider | Config Value | API Key Required | Notes |
|----------|-------------|------------------|-------|
| Bing Maps | `bing` | No | Recommended, same source as MSFS 2020/2024. Good global coverage |
| Google GO2 | `go2` | No | Free, Google Maps via public tile servers |
| Apple Maps | `apple` | No | High quality imagery, tokens auto-acquired |
| ArcGIS | `arcgis` | No | ESRI World Imagery, good global coverage |
| MapBox | `mapbox` | Yes (freemium) | Requires free account at mapbox.com |
| Google Maps | `google` | Yes (paid) | Official API, strict rate limits (15,000 requests/day) |
| USGS | `usgs` | No | US coverage only, excellent quality orthoimagery |

For providers that need an API key, add the key in the same section:

{{< code lang="ini" copy="true" >}}
[provider]
type = mapbox
mapbox_access_token = pk.eyJ1...your-token-here
{{< /code >}}

{{< code lang="ini" copy="true" >}}
[provider]
type = google
google_api_key = AIzaSy...your-key-here
{{< /code >}}

### Cache

Controls how much memory and disk space XEarthLayer uses for caching tiles. Larger caches mean fewer repeat downloads.

{{< code lang="ini" copy="true" >}}
[cache]
memory_size = 512 MB
disk_size = 20 GB
dds_disk_ratio = 0.6
directory = /mnt/nvme/xearthlayer-cache
{{< /code >}}

| Parameter | Default | Description |
|-----------|---------|-------------|
| `memory_size` | `512 MB` | RAM for the in-memory tile cache. This is a staging buffer for tiles X-Plane is actively reading, not the retention layer: the DDS disk cache is what saves you re-downloading. The setup wizard recommends RAM ÷ 12, rounded to the nearest whole GB and clamped to between 500 MB and RAM ÷ 4. With night lighting enabled, night textures share it (see [Night Lighting](#night-lighting)) |
| `disk_size` | `20 GB` | Disk space for the persistent cache, shared between completed DDS tiles and the raw image chunks they are built from. Larger values reduce repeat network requests. With night lighting enabled, 5% of this budget goes to the night texture cache first; the rest is split as below |
| `dds_disk_ratio` | `0.6` | Fraction of `disk_size` given to the DDS tile cache (0.0 to 1.0). The remainder goes to the raw chunk cache. A value outside that range stops XEarthLayer at startup with a message naming the setting |
| `directory` | `~/.cache/xearthlayer` (`~/Library/Caches/XEarthLayer` on macOS) | Where cached tiles are stored on disk. Use a drive separate from your system drive if possible, as cache writes are high |

{{< callout type="tip" >}}
For best performance, place the cache directory on a fast NVMe or SSD that is not your primary system volume. XEarthLayer writes heavily to it during flight.
{{< /callout >}}

{{< callout type="tip" >}}
Size values support `KB`, `MB` and `GB` suffixes, decimals, and a bare `B` suffix, so `500 MB`, `4 GB`, `2.6GB` and `1500000000B` are all valid.
{{< /callout >}}

{{< callout type="info" >}}
`dds_disk_ratio` divides the disk budget between encoded DDS tiles and the raw image chunks they are built from. The default of `0.6` gives 60% to DDS tiles, which are the more expensive of the two to reproduce.
{{< /callout >}}

Each imagery provider keeps its own tiles and its own downloaded chunks, in a folder named after the provider inside the cache directory, so switching provider never mixes two providers' imagery in one tile. Night lighting textures live in a `night` folder beside them. Before 0.5.1 the chunks of every provider were shared; XEarthLayer deletes those old shared chunks in the background the first time it starts, and downloads them again only as they are needed. `xearthlayer cache clear` deletes these cache folders and nothing else in the cache directory.

### Network Connections

Controls how many network connections XEarthLayer opens at once. It downloads each scenery tile as 256 image chunks in parallel and keeps connections open to the imagery servers, so during a scene load it can have a thousand requests in flight. Some home routers and internet provider boxes cannot track that many connections and drop the whole network rather than refusing new ones.

{{< code lang="ini" copy="true" >}}
[network]
connections = high
{{< /code >}}

| Level | Connections | For |
|-------|-------------|-----|
| `max` | All that XEarthLayer is designed for (the limits of 0.5.0 and earlier) | Prosumer or enterprise network hardware (Ubiquiti, Cisco, Juniper, QNAP and the like) |
| `high` (default) | 75% of `max` | Capable home routers (TP-Link, Netgear, Asus, Eero, Google, Wyze and the like) |
| `medium` | 50% of `max` | The router or box your internet provider supplied, and mid-range home routers |
| `low` | 25% of `max` | Older or low spec routers, and any network that drops out at a higher level |

The level scales every connection limit together, rounded up:

| Limit | `max` | `high` | `medium` | `low` |
|-------|-------|--------|----------|-------|
| Imagery requests for the tiles X-Plane is waiting on | 1,024 | 768 | 512 | 256 |
| Imagery requests for prefetch | 1,024 | 768 | 512 | 256 |
| Idle connections kept open to each imagery server (HTTP/1.1 servers only) | 1,024 | 768 | 512 | 256 |
| Package part downloads (`concurrent_downloads` = 5) | 5 | 4 | 3 | 2 |
| Package part downloads (`concurrent_downloads` = 10) | 10 | 8 | 5 | 3 |

From 0.5.2 the level sets how many imagery requests are in flight, and how they travel depends on the server. Servers that speak HTTP/2 (Apple, Bing, Google, GO2, Mapbox and USGS today) carry up to 100 requests on each connection, so even `max` opens at most 21 connections to each of them, and `high` at most 16. ArcGIS answers HTTP/1.1 and takes one connection per request, as every provider did before 0.5.2, and so does Apple while it has fallen back to its MapKit JS servers. Connections still being opened count against the limit too, and are given up after 5 seconds. If your network drops out on a provider that speaks HTTP/2 at `high`, try `medium`; on ArcGIS, `low` helps most.

It changes only how much of your connection XEarthLayer uses, not how much of your CPU or disk.

Lower levels load scenery more slowly, so tiles show their placeholder for longer when X-Plane needs many at once. The setup wizard asks for the level, explains what a network dropping out looks like, and warns when you choose `max`. A change takes effect the next time `xearthlayer run` starts, and for the package manager on its next download.

{{< callout type="warning" >}}
**If your whole network drops out while XEarthLayer is downloading**, this is the setting to change. Lower it one step at a time, `medium` first and then `low`: `xearthlayer config set network.connections medium`. See [My router or network drops out](/docs/faq/#my-router-or-network-drops-out-while-xearthlayer-is-running) for how to recognise it.
{{< /callout >}}

{{< callout type="info" >}}
From 0.5.2, `high` opens 75% of `max` (80% in 0.5.1), and `low` opens 25% (65% in 0.5.1). To keep the old limits on network hardware that handles them, run `xearthlayer config set network.connections max`.
{{< /callout >}}

---

## Advanced Settings

The sections below cover advanced tuning. Each is self-contained with sensible defaults that work for most systems. Only change these if you have a specific reason to.

### DDS Encoding

Controls the compression backend used to encode satellite imagery into DDS textures. XEarthLayer encodes BC1 (DXT1) textures, about 11.2 MB per 4096x4096 tile. There is no format setting: BC3 never produced usable scenery and was removed in 0.5.1, along with `texture.format`.

{{< callout type="info" >}}
Generated tiles carry a complete mipmap chain, 13 levels for a 4096x4096 texture. X-Plane clamps its sampling at the last declared level, so a full chain is what keeps distant terrain from banding along contours at grazing angles. Each smaller level is averaged from the one above in linear light, so distant towns, hills and coasts keep the brightness they have up close. See [How It Works](../how-it-works/).
{{< /callout >}}

| Parameter | Default | Description |
|-----------|---------|-------------|
| `compressor` | `ispc` | Compression backend: `software`, `ispc` (SIMD, on the CPU), `gpu` (every tile to a GPU) or `auto` (each tile to the CPU or a GPU, whichever is expected to finish it first). Any other value stops XEarthLayer with a message when the file is read |

| Backend | Speed | CPU Usage | When to Use |
|---------|-------|-----------|-------------|
| `software` | Slowest | High | Fallback when ISPC or GPU are unavailable |
| `ispc` | Fast (5-10x) | High | Default. Best overall performance for most users |
| `gpu` | Fast | Low | Comparing encoders: every tile waits for a GPU |
| `auto` | Fast | Lower | When a GPU other than X-Plane's is available, such as an integrated GPU while a discrete card runs X-Plane |

With `auto`, each tile X-Plane is waiting for goes to the CPU or to one of XEarthLayer's GPUs, whichever is expected to finish it first, and prefetch tiles go to a GPU whenever one is ready, leaving the CPU to X-Plane. XEarthLayer measures each GPU at startup (a second or two, during which the CPU encodes) and keeps measuring as tiles finish, so the choice follows X-Plane's load. With `gpu`, every tile goes to a GPU and waits for it; the CPU takes a tile only after a GPU failure, or when a tile X-Plane is waiting for has waited more than two seconds. On macOS `auto` encodes on the CPU.

Each GPU times two compression kernels on a test tile at startup and keeps the faster, because which one wins depends on the GPU and its driver. There is no setting for it; the figures are in the log. A GPU that fails or stops responding is taken out of use for the rest of the session, its line on the dashboard's Processors pane turns red with the reason, and its tiles are encoded on the CPU, with the same result `ispc` gives. A tile the GPU has already taken when it fails is built again on the CPU, so X-Plane does not get a magenta tile for it.

Which GPUs XEarthLayer encodes on is set in the [GPU Selection](#gpu-selection) section below: by default, every GPU except the one X-Plane renders with. The dashboard's Processors pane has a line for the CPU and each GPU, with its load and the tiles it encodes per second, and the Status pane's Encoding line names the backend (`auto: CPU + 2 GPUs`, `ispc`, `gpu: Radeon 890M`).

On a machine whose only GPU is the one X-Plane renders with (every Apple Silicon Mac, any single-GPU PC), `gpu` is honoured, but XEarthLayer logs a warning at startup and the Status pane marks the Encoding line with an amber `!`, because encoding then competes with the simulator. The setup wizard keeps `ispc` on such a machine.

{{< callout type="tip" >}}
GPU encoding is for systems with a GPU sitting idle while another runs X-Plane, typically an integrated GPU beside a discrete card. Set `compressor = auto` and, if XEarthLayer has not guessed X-Plane's GPU right, run `xearthlayer config gpu`. On one GPU, stay on `ispc`.
{{< /callout >}}

`xearthlayer run --compressor auto` (or `ispc`, `gpu`, `software`) uses another encoder for one session without changing the file.

{{< code lang="ini" copy="true" >}}
[texture]
compressor = auto
{{< /code >}}

### GPU Selection

Chooses the GPU XEarthLayer leaves to X-Plane and the GPUs it encodes on, with `texture.compressor = gpu` or `auto`. This section does not exist on macOS, where X-Plane renders with the Mac's one GPU: XEarthLayer neither writes nor reads it there, and `xearthlayer config get` and `config set` refuse its settings.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `xplane_device` | empty | The GPU X-Plane renders with: `integrated`, `discrete`, a `pci:` address or a name. One that matches several GPUs means all of them, and XEarthLayer leaves each alone. Empty: the discrete GPU when there is exactly one, else the integrated GPU. With several discrete GPUs and this empty, all of them are taken to be X-Plane's, so `auto` encodes on none of them and says so in the log |
| `devices` | `auto` | `auto` (every GPU except X-Plane's), or a comma-separated list of `integrated`, `discrete`, `pci:` addresses or names |

A GPU can be named in four ways, in either setting:

- `integrated`: the integrated GPU (the Radeon in a Ryzen, for example). In `devices`, the first integrated GPU that is not X-Plane's.
- `discrete`: the discrete GPU. In `devices`, the first discrete GPU that is not X-Plane's.
- A name: the GPUs whose name is exactly this, ignoring case, else those whose name contains it (`Radeon`, `RTX 5090`). `RTX 4070` selects an RTX 4070 rather than an RTX 4070 Ti. In `devices`, the first of them that is not X-Plane's.
- `pci:0000:01:00.0`, or `pci:01:00.0` as `lspci` prints it: the GPU at that PCI address. This is how two GPUs of one model are told apart; `xearthlayer diagnostics` lists each GPU's address, and the setup wizard and `xearthlayer config gpu` write it for you when two GPUs share a name.

Naming X-Plane's GPU in `devices` is allowed, to compare, and warned about at startup and on the Status pane. With `compressor = gpu`, a list that selects no other GPU falls back on X-Plane's GPU, with the same warning.

{{< code lang="ini" copy="true" >}}
[gpu]
xplane_device = NVIDIA GeForce RTX 5090
devices = auto
{{< /code >}}

or, to choose the GPUs yourself:

{{< code lang="ini" copy="true" >}}
[gpu]
xplane_device = NVIDIA GeForce RTX 5090
devices = integrated, RTX 4090
{{< /code >}}

The easiest way to set both is `xearthlayer config gpu`: it lists your GPUs and asks which one X-Plane renders with and which of the others XEarthLayer may use. The setup wizard asks the same question on a machine with two GPUs or more. See [CLI Reference](../cli-reference/#xearthlayer-config-gpu).

A malformed `pci:` address, or the same entry twice in `devices`, is refused when the file is read and by `xearthlayer config set`. XEarthLayer checks the rest when it starts, before anything is mounted. With `gpu`, an entry that matches no GPU, or two entries naming one GPU, stops the startup with the list of GPUs it found; with `auto`, an entry that matches no GPU is logged and left out. One line in the log names X-Plane's GPU and the GPUs XEarthLayer encodes on.

Run `xearthlayer diagnostics` to see the GPU adapters XEarthLayer can use. Only Vulkan, Metal and DX12 adapters are listed; OpenGL is never probed. On a machine whose only adapter is OpenGL there is no GPU to encode on: `auto` says so and encodes on the CPU, and `gpu` stops at startup.

{{< callout type="info" >}}
In 0.5.1 this was `texture.gpu_device`. A 0.5.1 configuration loads unchanged and selects the same GPU, and `xearthlayer config upgrade` moves the setting to `gpu.devices`. 0.5.1's default, `integrated`, becomes `auto`. An old value holding a comma cannot be one entry of the new list, so it is dropped and `config upgrade` says so; run `xearthlayer config gpu` to choose again. On macOS the old setting is dropped. With `gpu` on a PC whose only GPU is discrete, XEarthLayer now encodes on it with a warning, where 0.5.1 refused to start.
{{< /callout >}}

### Prefetch Tuning

Controls the Adaptive Prefetch System, which pre-loads tiles ahead of the aircraft to reduce scenery pop-in during flight. Prefetch runs in its own lane with its own download, CPU and disk pools, so its backlog never sits in front of a request from X-Plane. While X-Plane is waiting on a tile, the lane admits no new work. It still shares the CPU with the simulator, which is what `capacity_share` sizes.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `enabled` | `true` | Enable or disable predictive tile prefetching |
| `web_api_port` | `8086` | X-Plane Web API port for telemetry (position, heading, speed, altitude). Requires X-Plane 12.4.0 or later. Change only if X-Plane uses a non-default port |
| `cycle_interval_ms` | `2000` | Has no effect: cycles run at a fixed 2 second interval |
| `box_extent` | `7.0` | Maximum prefetch box extent per axis in degrees. The cruise-phase box scales with ground speed, from 3.5° at or below 40 kt up to this value at or above 450 kt |
| `box_max_bias` | `0.8` | Forward bias fraction (0.5-0.9). 0.8 means 80% of the box is ahead of the aircraft |
| `capacity_share` | `0.35` | Prefetch capacity as a fraction of the capacity X-Plane's own tile requests get (0.05 to 0.50). Lower it if prefetch costs frame rate |
| `window_buffer` | `1` | Extra DSF tiles kept around the edges of X-Plane's scenery window before a region becomes eligible for eviction |
| `stale_region_timeout` | `120` | Seconds before a region still marked in-progress is treated as stale and re-evaluated |

**Flight phase transitions:**

The prefetch system detects three flight phases and adjusts behaviour automatically:

- **Ground** (GS < 40 kt): Full-rate prefetch using ring strategy around current position
- **Transition** (takeoff detected): Prefetch suppressed while X-Plane loads takeoff scenery
- **Cruise** (climb confirmed): Prefetch ramps up from 25% to full rate over 30 seconds

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `takeoff_climb_ft` | `1000` | 200-5000 | Feet above takeoff altitude to release transition hold |
| `takeoff_timeout_secs` | `90` | 30-300 | Maximum seconds before timeout release |
| `landing_hysteresis_secs` | `15` | 5-60 | Sustained seconds at GS < 40 kt before landing detection |
| `ramp_duration_secs` | `30` | 10-120 | Duration of linear ramp to full prefetch rate |
| `ramp_start_fraction` | `0.25` | 0.1-0.5 | Starting prefetch fraction when ramp begins |

`enabled` is the only switch. `xearthlayer run --no-prefetch` turns prefetch off for one run without touching the file, and so does `xearthlayer run --no-cache`, because without the disk cache prefetched tiles would be dropped before they are needed. `prefetch.mode` was removed in 0.5.0: `mode = disabled` in an old file is read as `enabled = false`, any other value is ignored, and `xearthlayer config upgrade` rewrites it.

**Frame-rate governor:**

From 0.5.2, prefetch steps back when X-Plane's frame rate drops. When X-Plane runs below 30 fps for two seconds, XEarthLayer limits how fast prefetch tiles start, first to half the highest rate prefetch has kept up this session, then, every two seconds the frame rate stays low, to half the rate prefetch actually ran at, never below a tenth of that highest rate. It raises the limit a step every ten seconds X-Plane holds 30 fps, until prefetch runs freely again. A simulator that never reaches 30 fps (VR, heavy scenery) is judged against its own frame rate after 30 seconds at the lowest limit. The tiles X-Plane is waiting for are never limited; the prewarm of `run --airport` is.

There is no setting: with prefetch on, the governor is always there. It reads the frame rate from the X-Plane Web API and does nothing while X-Plane is paused, in replay or loading scenery. The dashboard's Processors pane shows what it is doing, and the Prefetch line reads `Throttled (frame rate)` while it limits.

{{< callout type="info" >}}
Telemetry is automatic. XEarthLayer connects to X-Plane's built-in Web API (port 8086 by default) for position, heading, speed, altitude and frame rate. X-Plane 12.4.0 or later is required; without the Web API, prefetch does not run and the frame-rate governor has nothing to read. Every tile X-Plane asks for is still served. If X-Plane uses a non-default port, set `web_api_port` to match.
{{< /callout >}}

{{< callout type="info" >}}
Prefetch tracks every 1°x1° region through a lifecycle. A region is marked as having no coverage only when the scenery index genuinely attributes zero tiles to it. A region whose tiles are merely slow to arrive is deferred on a 20/30/40/60 second ladder instead, so its tiles stay retryable. None of this is configurable; it is noted here because it shapes what the log reports. See [How It Works](../how-it-works/) for the full lifecycle.
{{< /callout >}}

{{< code lang="ini" copy="true" >}}
[prefetch]
enabled = true
capacity_share = 0.35
{{< /code >}}

### Cache Warming (Prewarm)

Pre-loads tiles around a departure airport before X-Plane starts, reducing initial scenery load times on a cold cache. It has no settings.

X-Plane loads a scenery window of about 3° of latitude around the aircraft, and a little more longitude the further you are from the equator (about 3° by 3.8° at 38° N). Prewarm takes that window centred on the airport, grows it by half a degree on every side, and prepares every 1°x1° DSF tile the result touches, so whatever X-Plane loads at startup is already cached. Textures that straddle the area's edge are prepared too, because the DSF tiles along the edge use them. Ocean tiles cost nothing.

| Airport | Area (rows x columns of 1° tiles) |
|---------|-----------------------------------|
| WSSS, 1° N | 5 x 5 |
| KSFO, 38° N | 5 x 6 |
| EDDF, 50° N | 5 x 7 |
| BIKF, 64° N | 5 x 9 |

Use the `--airport` flag when launching to activate prewarming:

{{< code lang="bash" copy="true" >}}
xearthlayer run --airport KJFK
{{< /code >}}

{{< callout type="info" >}}
Before 0.5.2, `prewarm.grid_rows` and `prewarm.grid_cols` set a fixed grid of 3 by 4 tiles, which could stop a column short of what X-Plane loads. They no longer do anything: a file that still sets them loads as before, and `xearthlayer config upgrade` removes them.
{{< /callout >}}

### Generation

Controls how long X-Plane waits for a tile.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `timeout` | `10` | Timeout in seconds for generating a single tile. If exceeded, a magenta placeholder is returned |

{{< code lang="ini" copy="true" >}}
[generation]
timeout = 10
{{< /code >}}

There is no thread setting: how many tiles are generated at once follows your CPU's logical core count. `generation.threads` was never read; `xearthlayer config upgrade` removes it, and a file that still sets it loads as before.

{{< callout type="warning" >}}
`generation.timeout` bounds how long a blocking FUSE read waits for a tile before a magenta placeholder is returned, so X-Plane is never left stalling. If you see placeholders on scenery that should be available, raise this value. See the [FAQ](../faq/#help-i-am-seeing-magenta-tiles-on-the-scenery-when-i-fly) for the full diagnosis.
{{< /callout >}}

### Executor

The executor is the core tile processing engine. Only its per-chunk download behaviour is configurable; concurrency is derived from your host's logical core count.

Each 4096x4096 scenery tile is assembled from 256 chunks — a 16x16 grid of 256x256 source images — so a single stalled chunk is what `max_retries` and `request_timeout_secs` exist to recover from.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `request_timeout_secs` | `10` | HTTP request timeout per chunk in seconds. Raise it on a slow or lossy connection: a tile with a failed chunk is served but never cached, so the same tiles are regenerated on every flight. A chunk the provider has no imagery for (open water, mostly) does not count: such a tile is cached from 0.5.2 |
| `max_retries` | `3` | Attempts per chunk, the first included. An HTTP 404 (no imagery at that position) fails on the first attempt and is never retried |

A failed chunk download is tried again with exponential backoff: with the default of 3 attempts, the second starts 200 ms after the first fails and the third 400 ms after the second; a higher `max_retries` keeps doubling. The base delay is a constant, not a setting.

For the tiles X-Plane is waiting for, a chunk still downloading a third of the way to the tile's `generation.timeout` gets a second request beside the first, and the first usable answer is used. One stalled download no longer costs the tile its whole time, and a long `request_timeout_secs` does not hold up X-Plane's tiles: it only caps how long each request may take. The second request counts against [`network.connections`](#network-connections) like any other. Prefetch never sends one.

{{< code lang="ini" copy="true" >}}
[executor]
request_timeout_secs = 10
max_retries = 3
{{< /code >}}

{{< callout type="info" >}}
**Resource pool capacities are not configurable.** The network, CPU and disk I/O pool sizes are derived from your host's logical core count using multipliers tuned by flight testing.
{{< /callout >}}

### FUSE Kernel Parameters (Linux)

Controls Linux FUSE kernel limits for concurrent background requests. The kernel's default limits (12 max background / 9 congestion threshold) are far too low for X-Plane's concurrent scenery reads. These settings have no effect on macOS, where macFUSE serves generated textures through the kernel page cache instead.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `max_background` | `256` | Maximum pending background FUSE requests before the kernel queues them |
| `congestion_threshold` | `192` | Kernel starts throttling when pending requests exceed this. Convention: 75% of `max_background` |

{{< callout type="warning" >}}
These are advanced kernel-level parameters. The defaults are tuned to prevent sim freezes at DSF tile boundaries. Only increase these if you experience boundary freezes. The `congestion_threshold` should always be less than `max_background`.
{{< /callout >}}

{{< code lang="ini" copy="true" >}}
[fuse]
max_background = 256
congestion_threshold = 192
{{< /code >}}

### Logging

Controls where `xearthlayer run` writes its log.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `file` | `~/.local/state/xearthlayer/xearthlayer.log` (`~/Library/Logs/XEarthLayer/xearthlayer.log` on macOS) | The log `xearthlayer run` writes. Emptied at every start, so copy a flight's log aside before the next run if you may need it. Supports `~` expansion |

{{< code lang="ini" copy="true" >}}
[logging]
file = ~/.local/state/xearthlayer/xearthlayer.log
{{< /code >}}

Only `xearthlayer run` writes this file. The package manager and the `packages` commands write their own log, `xearthlayer-packages.log`, beside it, appended to with a "Session started" line per command. Every other command writes no log.

### Package Manager

Controls where regional scenery packages are downloaded, installed and linked. Most users never need to change these — the setup wizard writes them.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `library_url` | `https://xearthlayer.app/packages/v2/xearthlayer_package_library.txt` | URL of the package library index. Override only if you are using a custom package source. A file still naming the pre-0.5.0 library is rewritten to v2 on first start |
| `install_location` | `~/.local/share/xearthlayer/packages` | Where installed packages are stored (`~/Library/Application Support/XEarthLayer/packages` on macOS) |
| `custom_scenery_path` | (auto-detect) | X-Plane Custom Scenery directory used for overlay symlinks. Falls back to `xplane.scenery_dir` |
| `auto_install_overlays` | `false` | Automatically install the matching overlay package when installing an ortho package |
| `disable_overlays` | `false` | Suppress every XEarthLayer overlay at runtime (see below) |
| `xworld_pro` | `false` | Give SimHeaven X-World Pro priority: leave XEarthLayer overlays out on the continents it covers. See [X-World Pro](../x-world-pro/) |
| `temp_dir` | `~/.cache/xearthlayer/tmp` | Temporary directory for package downloads (`~/Library/Caches/XEarthLayer/tmp` on macOS). Needs room for about one download at a time. The default avoids the system temp directory, which is often RAM-backed on Linux |
| `concurrent_downloads` | `5` | Number of concurrent part downloads (1 to 10), scaled by [`network.connections`](#network-connections) |

`disable_overlays` is a runtime control, not an install-time one. When set to `true`, `xearthlayer run` removes the consolidated `yzXEL_overlay/` folder from Custom Scenery on startup so X-Plane does not load XEarthLayer overlays. The overlay packages stay on disk, and setting it back to `false` reinstates them with no re-download. It is worldwide. If the conflict is SimHeaven X-World Pro, use `xworld_pro` instead: it turns overlays off only on the continents X-World Pro covers and leaves them on everywhere else.

{{< code lang="ini" copy="true" >}}
[packages]
install_location = ~/.local/share/xearthlayer/packages
auto_install_overlays = true
disable_overlays = false
xworld_pro = false
{{< /code >}}

### Night Lighting

Controls the lit textures XEarthLayer generates for cities at night. See [Night Lighting](../night-lighting/) for how it works.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `enabled` | `true` | Serve generated lit textures. `false` serves a minimal dark texture instead and reserves no disk cache |
| `brightness` | `1.0` | Overall brightness of the lit ground, 0.5 to 1.5 |

Lit textures are built on your machine from the lit art in the X-Plane installation behind your Custom Scenery path. No package carries that art. If the installation cannot be found, lit textures stay dark whatever `enabled` says, and the dashboard's Status pane says so.

While `enabled` is `true`, 5% of `cache.disk_size` is reserved for generated lit textures, whether or not any installed package carries night lighting recipes. Night lighting also takes 15% of `cache.memory_size` for the lit textures it keeps in memory, and scenery tiles keep the other 85%. Below about 1.7 GB, where 15% would be less than 256 MB, night lighting keeps 256 MB on top of the memory cache instead. A brightness change, an X-Plane update or a package update regenerates the affected textures without a cache clear.

{{< code lang="ini" copy="true" >}}
[night]
enabled = true
brightness = 1.0
{{< /code >}}

### Terminal Dashboard

| Parameter | Default | Description |
|-----------|---------|-------------|
| `symbols` | `auto` | Symbols on the dashboard's Status pane: `auto`, `emoji` or `plain` |

The Status pane leads each feature line with an emoji. A terminal without a colour emoji font draws empty boxes instead, so `plain` substitutes check, cross and warning marks. `auto` picks emoji only when the terminal type, locale, SSH status and font all say they will draw, and logs its choice at startup. Over SSH the fonts that matter are on the machine you type at, which XEarthLayer cannot see, so set `emoji` there if your terminal draws them.

{{< code lang="ini" copy="true" >}}
[tui]
symbols = auto
{{< /code >}}

### Update Check

| Parameter | Default | Description |
|-----------|---------|-------------|
| `update_check` | `true` | Check for a new version on startup. Performs a single HTTP request once per day, cached locally. No telemetry is sent |

{{< code lang="ini" copy="true" >}}
[general]
update_check = true
{{< /code >}}

---

## Settings With a Range

Every setting with a range on this page (the cache ratio, the prefetch box and timing settings, the FUSE limits and night lighting brightness) is checked when `config.ini` is read, by the same rule as `xearthlayer config set`. A value outside its range, from editing the file by hand for example, stops XEarthLayer with a message naming the setting and its range. `prefetch.box_extent = 6.5`, the default before 7.0, is read as 7.0, and `xearthlayer config upgrade` rewrites it.

A `config.ini` that cannot be read at all is never replaced with the defaults: commands stop with a message naming the file and the setting to correct, and change nothing.

## Obsolete Settings

Configuration files written by older versions may contain settings that XEarthLayer no longer uses. They are ignored rather than rejected, so an old file still loads, but they describe nothing the software does.

| Setting | Replacement |
|---------|-------------|
| `prefetch.mode` | `prefetch.enabled`. `mode = disabled` is read as `enabled = false`; other values are ignored |
| `prefetch.calibration_aggressive_threshold` | None. Automatic mode selection was removed in 0.5.0; it never ran |
| `prefetch.calibration_opportunistic_threshold` | None. As above |
| `prefetch.calibration_sample_duration` | None. As above |
| `executor.max_concurrent_jobs` | None. It named no limit; job admission is bounded by the resource pools |
| `executor.retry_base_delay_ms` | None. The backoff base is a constant |
| `cache.disk_io_profile` | None. Disk I/O concurrency is not derived from a storage profile |
| `executor.network_concurrent` | None. Pool capacities are derived from your logical core count |
| `executor.cpu_concurrent` | None. As above |
| `executor.disk_io_concurrent` | None. As above |
| `download.timeout` | `executor.request_timeout_secs` |
| `control_plane.max_concurrent_jobs` | None |
| `control_plane.stall_threshold_secs` | None. Stall detection is not configurable |
| `control_plane.health_check_interval_secs` | None. As above |
| `texture.format` | None. XEarthLayer encodes BC1 only since 0.5.1 |
| `fuse.macos_backend` | None. macOS mounts through macFUSE's FSKit backend only since 0.5.1 |
| `texture.gpu_device` | `gpu.devices`. Read as `gpu.devices` while that is not set, and moved there by `xearthlayer config upgrade`; `integrated` becomes `auto`. See [GPU Selection](#gpu-selection) |
| `generation.threads` | None. It was never read; tile generation follows your CPU's logical core count |
| `prewarm.grid_rows` | None. The prewarm area is computed from X-Plane's scenery window since 0.5.2 |
| `prewarm.grid_cols` | None. As above |

To remove them:

{{< code lang="bash" copy="true" >}}
xearthlayer config upgrade --dry-run   # Preview
xearthlayer config upgrade             # Apply
{{< /code >}}

A timestamped backup of your existing file is written before anything is changed.

The first start after upgrading reports how many obsolete settings the file still holds, and `xearthlayer config upgrade` can rewrite a retired value, move a setting to its new name (printing each move) and remove a retired key.
