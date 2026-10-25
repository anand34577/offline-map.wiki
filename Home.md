# Offline Map

A map server and web app that work with **no internet at all**. Give it an OpenMapTiles `.mbtiles` file and your whole LAN gets a modern map, search, turn-by-turn directions and standard tile URLs for your own apps.

## Start in one line

| System | Command |
|---|---|
| **Windows** (PowerShell) | `irm https://raw.githubusercontent.com/anand34577/offline-map/main/install.ps1 \| iex` |
| **Linux / macOS** | `curl -fsSL https://raw.githubusercontent.com/anand34577/offline-map/main/install.sh \| sh` |
| **Docker** | `docker run -d -p 8080:8080 -v /path/to/maps:/tiles:ro -v offlinemap-data:/data ghcr.io/anand34577/offline-map` |

Then open <http://localhost:8080>. Details: [[Installation]].

## What you get

- Five map styles (light, dark, streets, paper, ocean), labels in English, local script or both
- Search, "what's here?", find nearby (hospitals, fuel, police ...)
- Directions by car, bike or on foot with turn-by-turn steps ([[Directions]])
- Draw, measure, import GeoJSON / KML / GPX / CSV, saved places
- **OpenStreetMap-style PNG tiles**: `http://<server>:8080/{z}/{x}/{y}.png` ([[Tile-URLs-and-Integration]])
- Vector tiles, MapLibre styles, an embeddable map page and an Android library ([[Android-Integration]])

## Where to go next

| I want to... | Page |
|---|---|
| Install it | [[Installation]] |
| Change the port, map file, password | [[Configuration]] |
| Know what happens on first start | [[First-Start-and-Indexing]] |
| Use the map | [[Using-the-Map]] |
| Put the map into Leaflet, QGIS, an Android app | [[Tile-URLs-and-Integration]], [[Android-Integration]] |
| Call the HTTP API | [[HTTP-API]] |
| Fix a problem | [[Troubleshooting]] |
| Build it myself or install without internet | [[Building-from-Source]] |

**It never uses the internet.** Fonts, icons, styles and the web app are inside the single program file. Only the one-line installer needs GitHub, and [[Building-from-Source]] shows how to install without even that.
