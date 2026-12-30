# Virtual Norway: Oslo

Oslo's buildings and map data for [Virtual Norway](https://github.com/VirtualNorway/VirtualNorway), an open 3D reconstruction of Norway.

**[Open the Oslo demo](https://virtualnorway.net/)**

> **Status: first test.** This repository holds generated data for 16 km² of western Oslo, from Bogstad to Makrellbekken. Five apartment buildings have a simplified model; all others are generated. There are no permanent building IDs.

## How it fits together

This repository publishes only data. The viewer, tools and rules are in [VirtualNorway](https://github.com/VirtualNorway/VirtualNorway), and the viewer reads the files from here. [Why it is split this way](https://github.com/VirtualNorway/VirtualNorway/blob/main/docs/decisions/ADR-0015-repository.md).

| File in `site/` | Content |
|---|---|
| `world.json` | The region's origin and a list of all tiles |
| `tiles/15-{x}-{y}.{version}.json` | Everything in one square of about 611 m |

The squares follow the standard web map grid at zoom 15. The name of a tile changes with its content, so visitors never mix old and new data.

| In a tile | Content |
|---|---|
| `heights` | Terrain in centimetres above sea level (NN2000), 131 × 131 points from the south-west, including one row outside each edge. Each number is the change from the one before; the first in each row is the change from the first in the row before |
| `cover` | Forest around each terrain point, 0–9 |
| `buildings` | Outline `p` in metres east and north of the tile's middle, ground height `g`, wall height `h`, ridge height `r`, building number and type code `n`. A building with a recipe also has its parts in `d`, and one with real colours has them in `l` |
| `roads` | Kind (0 road, 1 path), estimated width, centre line |
| `plans` | Planned routes: width and line. Only in tiles that have one |
| `trees` | East, north and height in decimetres |

The files are made by [`build_tiles.py`](https://github.com/VirtualNorway/VirtualNorway/blob/main/demo/tools/build_tiles.py). **Do not edit them by hand.** [How to add more of Oslo](https://github.com/VirtualNorway/VirtualNorway/blob/main/demo/README.md#add-more-of-oslo). Generated files are in Git only for this test. Later they will be built and published without being stored here.

## Corrections

[`changes.json`](changes.json) holds corrections that the builder applies every time: buildings newer than the map data, and outlines that are wrong. Each entry names its public sources. A corrected building has a status `s` and a note `t` in its tile. A planned building that does not exist yet also has `f`.

| Correction | Date |
|---|---|
| Nye Røa senter, under construction: plain volume from the municipality's approval. The demolished petrol station is removed | 2026-12-30 |
| Existing Røa senter and its neighbours: ten parts with measured roof heights instead of one lump | 2026-12-30 |
| Huseby Park, planned: plain volumes from the zoning plan adopted 18 November 2026. The old boarding school is removed | 2026-12-30 |
| Shop beside Hovseterveien 68: separated from the apartment building | 2026-12-30 |
| Røa X: four new apartment blocks, plain volumes from measured heights | 2026-12-30 |
| Hovseter school, new building: whole shape instead of a strip | 2026-12-30 |
| Røa tunnel, planned: two of the routes being studied. The route is not decided | 2026-12-30 |

## Colours

[`colours.json`](colours.json) gives buildings simplified real colours, with a link to the page of each photo. The photos are used with the photographer's permission and are not copied. All other buildings are coloured by type.

## Recipes

A file in [`recipes/`](recipes/) describes buildings by floors, windows, balconies and entrances, with its sources and assumptions. The builder turns it into simple shapes.

| Recipe | Buildings |
|---|---|
| [`setra-borettslag.json`](recipes/setra-borettslag.json) | Hovseterveien 64, 66, 68, 82 and 84. Measured size, simplified facades |

## Known weaknesses

- Outlines are detected from images by a computer. Some buildings are missing, merged or slightly shifted.
- Roofs are flat or simple pitched roofs, estimated from 1 m height data.
- Building colours show the type of building, except where there is a recipe or an entry in `colours.json`. Trees have one generic shape.
- The T-bane line, lakes, streams, bridges and fences are missing.
- Some properties are left empty.

## Sources

| Data | Source | Licence |
|---|---|---|
| Terrain and surface heights (DTM1, DOM1), building points, municipal border | © [Kartverket](https://www.kartverket.no/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Building outlines | [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints) | [CDLA-Permissive-2.0](site/licences/CDLA-Permissive-2.0.txt) |
| Roads and paths | Contains data under the Norwegian licence for Open Government data (NLOD) distributed by Statens vegvesen | [NLOD](https://data.norge.no/nlod/en/2.0) |

All sources have been simplified and combined. OpenStreetMap, Google and aerial photographs have not been used.

The project has not chosen its own licence yet. The source licences above apply to the data in any case.

## Contributing

Model contributions are not open yet. If a building in the demo is wrong, please open an issue with the link from your address bar.
