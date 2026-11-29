# Labaid Signage (VR Bangla)

Builds of **Labaid Studio** and **Labaid Player**, VR Bangla's digital signage
system for Labaid, based on the open-source
[Tilecast](https://github.com/gbyo/tilecast) v1.4.0 release (AGPL-3.0).

VR Bangla's changes live in `bundle/` as git patches against Tilecast
v1.4.0 (`labaid-patches.tgz`, base64 in four parts). The full working copy is
the `labaid` branch of the Tilecast clone.

## Builds

Every push to `main` runs **Build Labaid players** (Actions tab). Download
the results from the run's Artifacts:

- `labaid-windows-player-x86_64`: `labaid-player.exe` with its `runtime`
  folder, unpackaged. Run `.\labaid-player.exe run --pair <server URL>`.
- `labaid-android-player-debug`: debug APK for Android TV boxes.

## License

AGPL-3.0, like Tilecast. Anyone who receives these players or uses the
server over a network is entitled to this source.
