# First start and indexing

The first time the server sees a map file it prepares two helper files in the data folder. **The map works immediately.** Search and directions switch on as each finishes; the web app shows progress.

| Step | All of India (2 GB file) | Output |
|---|---|---|
| Search index | about 4 minutes | `index/<map>.search.db` (about 410 MB) |
| Routing graph | about 2 minutes, about 2 GB RAM while building | `index/<map>.route.bin` (about 690 MB) |

After that the server is light: around 130 MB of its own memory. Results are reused on every start. They are rebuilt only if the `.mbtiles` file changes.

## Prepare in advance

To ship ready-made data (for example a Docker volume), build it first:

```sh
offlinemap index -mbtiles india.mbtiles -data ./data
```

## Rebuild

- the `-index rebuild` and `-routing rebuild` flags, or
- the search-index rebuild button in the web app Settings, or
- `POST /api/index/rebuild` and `POST /api/route/rebuild` (these need the API key if one is set).

## Low-memory computers

Routing needs about 2 GB of RAM only while it builds. If that is too much, build it on another computer with `offlinemap index` and copy the `data` folder, or set `-routing off`.

## Disk space

Plan for the map file plus about 1.2 GB for India-size data.
