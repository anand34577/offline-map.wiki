# Installation

You need one thing: a map file in **OpenMapTiles `.mbtiles`** format (for example `osm-2020-02-10-v3.11_asia_india.mbtiles`). Everything else is installed for you.

## Windows

Open **PowerShell** and run:

```powershell
irm https://raw.githubusercontent.com/anand34577/offline-map/main/install.ps1 | iex
```

To also set the map file and start automatically at login:

```powershell
$env:OFFLINEMAP_MBTILES = 'D:\maps\india.mbtiles'
$env:OFFLINEMAP_SERVICE = '1'
irm https://raw.githubusercontent.com/anand34577/offline-map/main/install.ps1 | iex
```

It installs to `%LOCALAPPDATA%\OfflineMap`. Double-click `start.cmd` there to run it, or type `offlinemap serve` in a new terminal.

## Linux

```sh
curl -fsSL https://raw.githubusercontent.com/anand34577/offline-map/main/install.sh | sh
```

With options (map file, run at boot):

```sh
curl -fsSL https://raw.githubusercontent.com/anand34577/offline-map/main/install.sh | OFFLINEMAP_MBTILES=/srv/maps/india.mbtiles OFFLINEMAP_SERVICE=1 sh
```

- As **root** it installs to `/opt/offlinemap` and sets up a systemd service.
- As a **normal user** it installs to `~/.offlinemap` and a user service.

Supported: Linux amd64, arm64, armv7 (Raspberry Pi), FreeBSD amd64.

## macOS

Same command as Linux. Intel and Apple Silicon are both supported. `OFFLINEMAP_SERVICE=1` creates a login item (launchd).

## Docker

```sh
docker run -d --name offlinemap --restart unless-stopped \
  -p 8080:8080 \
  -v /path/to/maps:/tiles:ro \
  -v offlinemap-data:/data \
  ghcr.io/anand34577/offline-map
```

Or with Compose (from the repository):

```sh
TILES_DIR=/path/to/maps docker compose up -d
```

On Windows use `-v D:/maps:/tiles:ro`. The image runs on amd64 and arm64.

## Installer options

| Variable | Meaning |
|---|---|
| `OFFLINEMAP_MBTILES` | Map file to serve |
| `OFFLINEMAP_PORT` | Port (default 8080) |
| `OFFLINEMAP_SERVICE=1` | Start automatically at boot / login |
| `OFFLINEMAP_VERSION` | A specific release such as `v1.0.0` |
| `OFFLINEMAP_DIR` | Install folder |
| `OFFLINEMAP_ARCHIVE` | Install from a downloaded file (no internet) |
| `OFFLINEMAP_UNINSTALL=1` | Remove the program (your data stays) |

## Update

Run the same one-line command again. Your settings and data are kept.

## Uninstall

```sh
curl -fsSL https://raw.githubusercontent.com/anand34577/offline-map/main/install.sh | OFFLINEMAP_UNINSTALL=1 sh
```

```powershell
$env:OFFLINEMAP_UNINSTALL = '1'; irm https://raw.githubusercontent.com/anand34577/offline-map/main/install.ps1 | iex
```

## Manual download

Every release has ready-made files on the [Releases page](https://github.com/anand34577/offline-map/releases): `offlinemap-<system>-<cpu>.zip` or `.tar.gz`, plus `checksums.txt`. Unpack and run `offlinemap serve -mbtiles <file>`. No installation needed.

## Other computers on your network

Open `http://<this-computer-ip>:8080`. If it does not load, allow port 8080 in the firewall:

- Windows: `netsh advfirewall firewall add rule name="Offline Map" dir=in action=allow protocol=TCP localport=8080`
- Linux (ufw): `sudo ufw allow 8080/tcp`
