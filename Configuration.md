# Configuration

There are three ways to change a setting. If several are used, the order is: **command-line flag, then environment variable, then `offlinemap.env` file**.

## 1. The `offlinemap.env` file (easiest)

The installer creates `offlinemap.env` next to the program. Open it in any text editor, change a line, restart the server.

```ini
OFFLINEMAP_MBTILES=D:\maps\india.mbtiles
OFFLINEMAP_ADDR=:8080
OFFLINEMAP_API_KEY=my-secret
```

`offlinemap.env.example` in the same folder lists every option with comments.

## 2. Environment variables

Every flag has an `OFFLINEMAP_<NAME>` variable, for example `-api-key` is `OFFLINEMAP_API_KEY`. This is how Docker is configured (`-e OFFLINEMAP_API_KEY=...`).

## 3. Command-line flags

`offlinemap serve -mbtiles D:\maps\india.mbtiles -addr :9000`

## All settings

| Flag | Variable | Default | Meaning |
|---|---|---|---|
| `-mbtiles` | `OFFLINEMAP_MBTILES` | `*.mbtiles` in the data folder | A file, a folder, or several separated by commas. Raster `.mbtiles` are supported too |
| `-data` | `OFFLINEMAP_DATA` | `./data` | Search index, routing graph, saved layers and places |
| `-addr` | `OFFLINEMAP_ADDR` | `:8080` | Listen address. `127.0.0.1:8080` = this computer only |
| `-api-key` | `OFFLINEMAP_API_KEY` | none | If set, saving layers/places and rebuilding indexes needs this key. Viewing stays open |
| `-public-url` | `OFFLINEMAP_PUBLIC_URL` | from the request | Set when behind a reverse proxy, e.g. `https://maps.company.local` |
| `-cors` | `OFFLINEMAP_CORS` | `*` | Allowed web origins for other sites calling the API. Empty disables |
| `-index` | `OFFLINEMAP_INDEX` | `auto` | Search index: `auto`, `off`, `rebuild` |
| `-routing` | `OFFLINEMAP_ROUTING` | `auto` | Routing graph: `auto`, `off`, `rebuild` |
| `-tls-cert`, `-tls-key` | `OFFLINEMAP_TLS_CERT`, `OFFLINEMAP_TLS_KEY` | none | Serve HTTPS. Browsers only allow "My location" on HTTPS or localhost |
| `-log-level` | `OFFLINEMAP_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |

## Common setups

**Several map files** (for example a country plus a satellite raster): put them all in one folder and point `-mbtiles` at the folder.

**Only this computer**: `OFFLINEMAP_ADDR=127.0.0.1:8080`

**Protect editing**: `OFFLINEMAP_API_KEY=some-long-secret`. Each user enters the key once in the web app: Settings, "API key for saving data".

**Move the data**: copy the data folder, then set `OFFLINEMAP_DATA` to the new place.

## Apply changes

- Windows: close the window running `start.cmd` and start it again. If installed with the service option: `Stop-ScheduledTask OfflineMap; Start-ScheduledTask OfflineMap`
- Linux: `sudo systemctl restart offlinemap` (or `systemctl --user restart offlinemap`)
- macOS: `launchctl kickstart -k gui/$(id -u)/com.offlinemap`
- Docker: `docker restart offlinemap`
