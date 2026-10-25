# Tile URLs and integration

Use this server anywhere you would use OpenStreetMap tiles.

## OpenStreetMap-style PNG tiles

```
http://<server>:8080/{z}/{x}/{y}.png
```

Same pattern as `https://tile.openstreetmap.org/{z}/{x}/{y}.png`. The `{s}` subdomain is not needed: leave it out. The server answers on any host name you give it.

| URL | Result |
|---|---|
| `/{z}/{x}/{y}.png` | 256 px tile, Atlas Light |
| `/{z}/{x}/{y}@2x.png` | 512 px tile for high-density screens |
| `/{style}/{z}/{x}/{y}.png` | `light`, `dark`, `streets`, `paper`, `ocean` |
| `/{z}/{x}/{y}.png?style=dark` | same, as a query |

Tiles are drawn on the fly from the vector data (about 20-40 ms each) and cached. Beyond the data's maximum zoom (14 for the India file) tiles are enlarged up to zoom 22. Place, water and street names in PNG tiles use Latin script; the vector map shows local-script labels.

### Leaflet
```js
L.tileLayer('http://maps.lan:8080/{z}/{x}/{y}.png', { maxZoom: 20, attribution: '© OpenStreetMap contributors' }).addTo(map);
```

### OpenLayers
```js
new ol.layer.Tile({ source: new ol.source.XYZ({ url: 'http://maps.lan:8080/{z}/{x}/{y}.png', maxZoom: 20 }) });
```

### QGIS
Layer, Add Layer, XYZ Tiles, New. URL `http://maps.lan:8080/{z}/{x}/{y}.png`.

### Android (osmdroid)
```kotlin
val source = XYTileSource("Offline", 0, 20, 256, ".png", arrayOf("http://192.168.1.10:8080/"))
mapView.setTileSource(source)
```

### MapLibre / Mapbox GL
Use the vector style instead: `http://maps.lan:8080/styles/light/style.json`.

## Vector tiles and styles

| URL | |
|---|---|
| `/styles/{light,dark,streets,paper,ocean}/style.json` | MapLibre / Mapbox GL style (`?lang=en`, `local` or `both`) |
| `/tiles/{tileset}/{z}/{x}/{y}` | Vector tile (PBF) |
| `/tiles/{tileset}.json` | TileJSON |

```js
new maplibregl.Map({ container: 'map', style: 'http://maps.lan:8080/styles/light/style.json' });
```

## Embed in a web page

```html
<iframe src="http://maps.lan:8080/embed?lat=19.07&lon=72.87&zoom=12" width="100%" height="400"></iframe>
```

Parameters and the `postMessage` API are documented at the top of `web/js/embed.js`.
