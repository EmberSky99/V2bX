# Backup notes (EmberSky99)

Independent backup of https://github.com/wyx2685/V2bX so deploys keep working if upstream disappears.

- `dev_new`: upstream source + own fixes. `V2bX install` now uses EmberSky99/V2bX-script.
- `vendored` branch: same source with `vendor/` committed (all Go deps, incl. wyx2685/sing-box_mod, wyx2685/xray-core, wyx2685/sing-vmess). Build offline-safe with `go build -mod=vendor`.
- Tags: all upstream tags; upstream's own v0.4.0 tag is kept as `v0.4.0-upstream` (this repo's `v0.4.0` is a self-built release).
- Releases: `v0.4.0` (self-built), `v0.4.0-upstream` (byte-identical upstream binaries).
- Docker: `ghcr.io/embersky99/v2bx` (copied from ghcr.io/wyx2685/v2bx).
- Install script: https://github.com/EmberSky99/V2bX-script

```bash
wget -N https://raw.githubusercontent.com/EmberSky99/V2bX-script/master/install.sh && bash install.sh
```
