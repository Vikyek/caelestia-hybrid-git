# caelestia-hybrid-git

An Arch Linux PKGBUILD package for **Caelestia Hybrid**, a unified Quickshell desktop shell merging **MiDnight Shell** and **OP-Caelestia** on top of upstream **Caelestia**.

## Package Architecture

- **C++ Caelestia Plugin**: Built via CMake/Ninja using `qt6-shadertools`, installing native QML plugin libraries (`caelestia-core`, etc.) to `/usr/lib/quickshell/plugins/`.
- **QML Modules & Assets**: Installs shell components, services, utils, assets, and configured `shell.qml` to `/usr/share/quickshell/caelestia/`.
- **Runtime Integration**: Integrates directly with `quickshell-git`, `caelestia-cli`, and system audio/hardware monitoring daemons.

## Build Instructions

### Manual Build via Makepkg

1. Clone or navigate to the package directory:
   ```sh
   cd ~/Projects/caelestia-hybrid-git
   ```
2. Build and package the release:
   ```sh
   makepkg -si
   ```

### Integration with `paru` / `paru-wrapper`

As part of Vikyek's custom AUR workflow (`paru` / `paruVki` / `paru-wrapper`), you can manage and install this package locally or through your local PKGBUILD repository:

```sh
# Build package and run optional Namcap preflight checks via paru-wrapper
paru-wrapper -B ~/Projects/caelestia-hybrid-git
```

### Integration with `MKVPKG`

To build and publish across your local cluster via `MKVPKG`:

```sh
mkvpkg-cluster build ~/Projects/caelestia-hybrid-git
```

## License

GPL-3.0-or-later — Vikyek <https://github.com/Vikyek>
