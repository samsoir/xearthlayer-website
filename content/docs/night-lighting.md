---
title: "Night Lighting"
description: "Cities on ortho scenery light up after dark, built on your machine from your own X-Plane and NASA's night lights."
weight: 45
---

Ortho scenery in X-Plane has always gone dark at night. X-Plane lights its terrain through the terrain type, and ortho scenery replaces those terrain types with its own, so wherever autogen lights did not reach, a city at night was a black hole with roads in it. XEarthLayer 0.5.0 lights it.

## What you see

![DA42 over San Francisco Bay Peninsula flying towards San Jose](/images/night-lights/DA42_sf_bay.webp)

Urban ground glows where your X-Plane art and NASA's night lights agree a city is, with soft edges between neighbourhoods and a street pattern that does not visibly repeat. Most of a city is lit a warm neutral LED white, as most cities that have converted their street lighting look from the air: residential streets most of all, about four in five neighbourhoods, at around 4000 K, and downtown at around 4500 K. The districts that remain sodium are a soft amber. The share and colour vary a little by region. Brightness follows the real world, so a large city is brighter than a small one and open country stays dark. Distant towns keep their light and colour rather than fading to orange.

Motorways and main roads carry chains of street lamps, described under [Road lights](#road-lights) below.

Close to the aircraft the lit layer fades to a quarter of its light in two steps, then switches off right around it, because that is where X-Plane's own 3D lights take over. The handover happens at the same distance at every texture quality setting.

## Road lights

Lit textures show street lamps along the roads the simulator actually draws. XEarthLayer reads them from the scenery X-Plane loads for each area, in the order your `scenery_packs.ini` gives it: the road overlays, such as SimHeaven X-World Pro, and airport packs, with each pack's road exclusions honoured as X-Plane honours them.

- **Motorways and main roads are lit**, the roads X-Plane lines with street lamps, as a regular chain of lamps like the simulator's own rather than a continuous band. Residential streets keep the city light around them, as X-Plane lights them with their houses.
- **In towns the lamps sit on top of the city light**, and between towns they stay faint.
- **Their colour follows the city light around them**: white where a neighbourhood is LED, soft amber where it is sodium.
- **Global Scenery's own roads are not used.** X-Plane draws the roads of only one base mesh per area, which is XEarthLayer's own wherever it serves night textures, so an area with no road overlay has no road lights, as it has no roads in the simulator. There is no setting for it.

Roads are read when X-Plane loads an area, before its night textures are needed. The roads of compressed overlays are kept in the night lighting disk cache, so each is decompressed once.

## Where the light comes from

![Over Ontario CA, looking west](/images/night-lights/ontario-ca.webp)

Night lighting is built from three sources, and only one of them is in the package.

1. **The package carries a recipe**, one per tile, in its `night/` folder: which Laminar urban and industrial terrain covers each part of the tile, and how bright the ground is at night. The recipes are produced by [OXO](https://github.com/XEarthLayer/ortho4-xearthlayer-orchestrator) when the world is built.
2. **Your X-Plane installation supplies the art.** The lit textures Laminar ships for its own terrain cannot be redistributed, so no package carries them. XEarthLayer reads them from the X-Plane installation behind your Custom Scenery path.
3. **NASA's Black Marble supplies the brightness**: the VIIRS annual night lights, at 15 arc-second resolution, from the instrument on NOAA-20.

When X-Plane asks for a lit texture, XEarthLayer bakes it on your machine from those three, and serves it through the same mount as the ortho textures, on a separate path that never queues behind a download.

## What it needs

- **A 0.5.0 scenery package.** The old continental packages carry no recipes. Packages without them are unaffected: their terrain names no lit texture, so X-Plane never asks for one.
- **A road overlay for road lights.** Street lamps come from the road overlays and airport packs in your Custom Scenery, X-World Pro and others. Without one, cities are still lit but roads between them are not.
- **An X-Plane installation behind your Custom Scenery folder.** If XEarthLayer cannot find it, lit textures stay dark whatever the setting says, and the dashboard's Status pane says so.
- **X-Plane's texture quality setting is read once at startup**, so a change to it takes effect on the next start.

## Performance Cost

| Resource | Cost |
|---|---|
| CPU | About 150 ms per lit texture, on its own small set of permits apart from the ortho pipeline |
| Memory | 15% of `cache.memory_size`, taken from it. Below about 1.7 GB, where that would be less than 256 MB, 256 MB on top of it instead |
| Disk | 5% of `cache.disk_size`, reserved whenever night lighting is enabled, whether or not any installed package carries recipes |
| Video memory | About 2.8 MB uploaded per ZL16 lit texture, whatever the quality setting |

Every disk entry carries a fingerprint of what it was built from: the generator version, your brightness setting, your Laminar art, the recipe files and the scenery packs that provide the roads. An X-Plane update, a package update, a brightness change or a change to your road overlays regenerates the affected textures on their own. You never need to clear the cache for it. Night lighting saved on disk by 0.5.0 is generated again the first time it is needed after upgrading, so the first night flight in each area does more work.

## Settings

{{< code lang="ini" copy="true" >}}
[night]
enabled = true
brightness = 1.0
{{< /code >}}

| Setting | Default | Description |
|---|---|---|
| `enabled` | `true` | Serve generated lit textures. `false` serves a 152-byte black texture instead and reserves no disk cache |
| `brightness` | `1.0` | Scales the light, 0.5 to 1.5 |

Night lighting is on by default. Turn it off if you would rather have the disk back, or if you prefer dark ortho.

## Checking it is working

The dashboard's Status pane has a line for night lighting. It reads enabled or disabled, or warns that the X-Plane installation could not be found and dark textures are being served. If the line is green and your cities are still dark, you are either very close to the ground (the layer fades out near the aircraft on purpose) or flying an old package. If cities are lit but roads are not, check that a road overlay, such as X-World Pro, covers the area.

With `xearthlayer run --debug`, the flight log gets a `Night lighting: summary` line every minute in which night textures were read: how each read was served (from memory, from the disk cache, generated, or dark) and how long it took.

## Attribution

> NASA VIIRS Land Science Investigator-led Processing System. (2025). *VIIRS/JPSS1 Lunar BRDF-Adjusted Nighttime Lights Yearly L3 Global 15 arc second Linear Lat Lon Grid* [Dataset](https://doi.org/10.5067/VIIRS/VJ146A4.002). NASA Level 1 and Atmosphere Archive and Distribution System Distributed Active Archive Center. Date Accessed: 2026-10-16
