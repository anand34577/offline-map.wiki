# HTTP API

All endpoints are on the same port. CORS is open by default. When an API key is set, changes (`POST`, `PUT`, `PATCH`, `DELETE`) need the header `X-API-Key: <key>`.

| Endpoint | Description |
|---|---|
| `GET /{z}/{x}/{y}.png` | Raster tile ([[Tile-URLs-and-Integration]]) |
| `GET /tiles/{tileset}/{z}/{x}/{y}` | Vector tile |
| `GET /tiles/{tileset}.json` | TileJSON |
| `GET /styles/{theme}/style.json?lang=` | MapLibre style |
| `GET /api/search?q=&lat=&lon=&limit=` | Search with autocomplete |
| `GET /api/reverse?lat=&lon=` | Address of a point |
| `GET /api/nearby?lat=&lon=&category=&radius=` | Places nearby; `GET /api/categories` lists the categories |
| `GET /api/route?points=lon,lat;lon,lat&profile=car` | Directions (`profile` is `car`, `bike` or `foot`; `POST` with JSON `{"points":[[lon,lat],...],"profile":"car"}` also works) |
| `GET /api/route/status`, `GET /api/index` | Build progress |
| `GET/POST/PUT/PATCH/DELETE /api/layers[/{id}]` | Shared data layers; `/api/layers/{id}/geojson` |
| `GET/POST/PUT/DELETE /api/bookmarks[/{id}]` | Saved places |
| `GET /api/config`, `GET /api/health` | App configuration, health check |
| `GET /embed` | Embeddable map |

## Example: directions
```sh
curl "http://localhost:8080/api/route?points=72.8777,19.0760;73.8567,18.5204&profile=car"
```
Returns `distance` (metres), `duration` (seconds), `geometry` (a GeoJSON line) and `legs[].steps[]` with texts like "Turn left onto MG Road".

## Example: search
```sh
curl "http://localhost:8080/api/search?q=airport&limit=5"
```
