# Troubleshooting

**"no .mbtiles file found"**
Tell it where the map is: set `OFFLINEMAP_MBTILES` in `offlinemap.env`, or copy the file into the data folder. See [[Configuration]].

**The page does not open from another computer**
The firewall is blocking port 8080 ([[Installation]]), or the server listens only on this computer (`OFFLINEMAP_ADDR=127.0.0.1:8080`). Use `:8080`.

**Search or directions say "building"**
Normal on first start. Wait a few minutes ([[First-Start-and-Indexing]]).

**Directions never become ready**
Routing needs about 2 GB RAM to build. Check the log for "out of memory". Build elsewhere with `offlinemap index` and copy the data folder.

**"My location" does not work**
Browsers allow it only on `localhost` or HTTPS. Use `-tls-cert` and `-tls-key`, or a reverse proxy with HTTPS.

**The map is blank**
The file is not an OpenMapTiles vector file, or the area is outside it. Check `http://localhost:8080/api/tilesets`.

**Local-language labels are missing in PNG tiles**
PNG tiles draw Latin-script names only. The vector map supports every script ([[Tile-URLs-and-Integration]]).

**macOS: "cannot be opened because the developer cannot be verified"**
The installer clears this. If you downloaded manually: `xattr -d com.apple.quarantine offlinemap`.

**Windows SmartScreen warns**
Choose "More info", then "Run anyway". The program is not code-signed. The installer unblocks it for you.

**Logs**
Run `offlinemap serve -log-level debug` in a terminal. As a Linux service: `journalctl -u offlinemap -f`.

**Still stuck**
Open an issue: <https://github.com/anand34577/offline-map/issues>
