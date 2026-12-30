# Virtual Norway: Oslo

Oslo's buildings and map data for [Virtual Norway](https://github.com/VirtualNorway/VirtualNorway), an open 3D reconstruction of Norway.

**[Open the Røa demo](https://virtualnorway.github.io/VirtualNorway/)**

> **Status: first test.** This repository holds generated data for 2 × 2 km around Røa and Hovseter. No building has been modelled by hand yet, and there are no permanent building IDs.

## How it fits together

This repository publishes only data. The viewer, tools and rules are in [VirtualNorway](https://github.com/VirtualNorway/VirtualNorway), and the viewer reads the files from here. [Why it is split this way](https://github.com/VirtualNorway/VirtualNorway/blob/main/docs/decisions/ADR-0015-repository.md).

| File in `site/roa/` | Content |
|---|---|
| `meta.json` | Origin (latitude, longitude), size, lowest height, and results of the build |
| `terrain.bin` | Heights every 5 m, in centimetres above the lowest height; unsigned 16-bit, south to north |
| `buildings.json` | Outline `p` in metres east and north, ground height `g`, wall height `h`, ridge height `r`, building number and type code `n` |
| `roads.json` | Kind (0 road, 1 path), estimated width, centre line |
| `trees.bin` | East, north and height in decimetres; signed 16-bit |

The files are made by [`build_data.py`](https://github.com/VirtualNorway/VirtualNorway/blob/main/demo/tools/build_data.py). **Do not edit them by hand.** Generated files are in Git only for this test. Later they will be built and published without being stored here.

## Known weaknesses

- Outlines are detected from images by a computer. Some buildings are missing, merged or slightly shifted.
- Roofs are flat or simple pitched roofs, estimated from 1 m height data.
- Building colours show the type of building. Trees have one generic shape.
- The T-bane line, streams, bridges and fences are missing.

## Sources

| Data | Source | Licence |
|---|---|---|
| Terrain and surface heights (DTM1, DOM1), building points | © [Kartverket](https://www.kartverket.no/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Building outlines | [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints) | [CDLA-Permissive-2.0](site/licences/CDLA-Permissive-2.0.txt) |
| Roads and paths | Contains data under the Norwegian licence for Open Government data (NLOD) distributed by Statens vegvesen | [NLOD](https://data.norge.no/nlod/en/2.0) |

All sources have been simplified and combined. OpenStreetMap, Google and aerial photographs have not been used.

The project has not chosen its own licence yet. The source licences above apply to the data in any case.

## Contributing

Model contributions are not open yet. If a building in the demo is wrong, please open an issue with the link from your address bar.
