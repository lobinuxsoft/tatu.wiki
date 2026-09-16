# Tatu

*Tatu* = armadillo in Guaraní. Steam backlog tracker, single-player cheat host, and a **portable game cartridge** — a removable drive that carries your Steam/GOG/DRM-free library plus a standalone launcher, so a game runs on any machine without needing Tatu installed there.

This wiki covers the parts that don't fit in the [README](https://github.com/lobinuxsoft/tatu#readme): the cartridge/launcher subsystem, architecture details, and design docs for in-progress epics.

## Pages

- **[Using Tatu](Using-Tatu)** — setup, sync, marking games finished, where each field comes from, where your data lives.
- **[Architecture](Architecture)** — crate layout, the cartridge/launcher split, where each piece runs.
- **[Cartridge and Launcher](Cartridge-and-Launcher)** — the removable-drive format, the Godot launcher, DRM handling (Goldberg/GOG/non-Steam), symlinks and Proton runtime bundling.
- **[Building](Building)** — build the tracker, the Godot launcher, and the AppImage.
- **[Save Sync Design](Save-Sync-Design)** — epic [#339](https://github.com/lobinuxsoft/tatu/issues/339): syncing DRM-free saves across machines via the cartridge and Syncthing.
- **[Roadmap and Status](Roadmap-and-Status)** — what's shipped, what's in flight, what's explicitly frozen.

## Quick links

- [README](https://github.com/lobinuxsoft/tatu#readme) — overview, backlog-tracker feature list, Steam data sources, config paths.
- [Open issues](https://github.com/lobinuxsoft/tatu/issues) · [CHANGELOG](https://github.com/lobinuxsoft/tatu/blob/main/CHANGELOG.md)
