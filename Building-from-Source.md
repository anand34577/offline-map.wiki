# Building from source and offline installs

## Build

Needs [Go](https://go.dev/dl/) 1.26 or newer. No other tools.

```sh
git clone https://github.com/anand34577/offline-map.git
cd offline-map
go build -o offlinemap ./cmd/offlinemap
./offlinemap serve -mbtiles /path/to/map.mbtiles
```

Cross-build all platforms with `./scripts/build.sh` (Windows: `scripts\build.ps1`). Files land in `dist/`.

While changing the web app, serve it straight from the folder: `go run ./cmd/offlinemap serve -mbtiles <file> -web-dir web`.

## Install on a computer with no internet at all

1. On a computer with internet, download the release file for the target system from the [Releases page](https://github.com/anand34577/offline-map/releases), plus `install.sh` or `install.ps1` if you want the installer.
2. Copy it and your `.mbtiles` to the target (USB drive).
3. Install:
   - Linux/macOS: `OFFLINEMAP_ARCHIVE=./offlinemap-linux-amd64.tar.gz OFFLINEMAP_MBTILES=/srv/india.mbtiles sh install.sh`
   - Windows: `$env:OFFLINEMAP_ARCHIVE='.\offlinemap-windows-amd64.zip'; $env:OFFLINEMAP_MBTILES='D:\india.mbtiles'; .\install.ps1`
   - Or just unpack the archive and run `offlinemap serve`.
4. **Docker**: run `docker save ghcr.io/anand34577/offline-map -o offlinemap.tar` where there is internet, copy the file, then `docker load -i offlinemap.tar` on the target.

## Releasing (maintainers)

Push a tag: `git tag v1.0.0 && git push origin v1.0.0`. The **Release** workflow builds binaries for Windows, Linux (amd64, arm64, armv7), macOS (Intel, Apple Silicon) and FreeBSD, publishes them with `checksums.txt` and the installers on the Releases page, and pushes the multi-architecture Docker image to `ghcr.io`.

The **Publish wiki** workflow copies the `wiki/` folder of the repository to this wiki on every change, so edit the pages there.
