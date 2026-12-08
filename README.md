# Mode Drawing Studio

Mode Drawing Studio marks emergency fittings on floor-plan PDFs and exports stamped drawings.

This repository is the public release feed. Download installers from [GitHub Releases](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases). The git tree does not contain the application.

## Download

The current release is **[v1.0.40](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/tag/v1.0.40)** ([latest release](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/latest)).

| Platform | Package | File |
| --- | --- | --- |
| Windows | Setup executable | [Mode-Drawing-Studio-Setup-1.0.40.exe](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/download/v1.0.40/Mode-Drawing-Studio-Setup-1.0.40.exe) |
| Linux | AppImage | [Mode-Drawing-Studio-1.0.40.AppImage](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/download/v1.0.40/Mode-Drawing-Studio-1.0.40.AppImage) |
| Linux | Debian package | [Mode-Drawing-Studio-1.0.40.deb](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/download/v1.0.40/Mode-Drawing-Studio-1.0.40.deb) |

Run the Windows file to install. On Linux, mark the AppImage executable and run it, or install the `.deb` with your package manager. Newer versions are added as GitHub Releases; use the latest release when one is newer than v1.0.40.

## Supported platforms

v1.0.40 publishes these packages:

- **Windows** — `Mode-Drawing-Studio-Setup-1.0.40.exe`, plus `Mode-Drawing-Studio-Setup-1.0.40.exe.blockmap`.
- **Linux** — `Mode-Drawing-Studio-1.0.40.AppImage` and `Mode-Drawing-Studio-1.0.40.deb`.

The file names do not state a CPU architecture. Linux packages have been attached since v1.0.22. Releases before that publish a Windows installer only. No macOS package is attached to any release.

## Updates

Each release includes updater manifests in the [electron-builder](https://www.electron.build/auto-update) feed format. An installed copy reads the manifest on the latest GitHub Release, compares `version`, checks the SHA-512, and downloads the file named in `path`.

For v1.0.40:

- **Windows** — [`latest.yml`](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/download/v1.0.40/latest.yml) sets `version: 1.0.40` and points `path` at `Mode-Drawing-Studio-Setup-1.0.40.exe`, with the file size and SHA-512. The `.exe.blockmap` published beside the installer is the block map for that download.
- **Linux** — [`latest-linux.yml`](https://github.com/AxiumDND/AxiumDND-mbus-emergency-fittings-releases/releases/download/v1.0.40/latest-linux.yml) lists the AppImage and the `.deb`, each with size and SHA-512. Its `path` is `Mode-Drawing-Studio-1.0.40.AppImage`, so the update package is the AppImage. The Debian package is the full-install asset listed in the same manifest.

A full installer for the same version is on the Releases page.
