# Building

## Requirements

- Rust stable: <https://rustup.rs>
- Linux only: WebKitGTK and GTK3 development headers. The frontend needs no toolchain — plain ES modules served straight out of `frontend/`.

| Platform | Dependencies |
|----------|--------------|
| Bazzite / Fedora Atomic | `rpm-ostree install webkit2gtk4.1-devel gtk3-devel` |
| Ubuntu / Debian | `apt install libwebkit2gtk-4.1-dev libgtk-3-dev pkg-config build-essential` |
| Arch | `pacman -S webkit2gtk-4.1 gtk3 pkgconf base-devel` |
| Windows | None beyond the MSVC toolchain. WebView2 ships with Windows 10/11. |

## Tracker (`tatu-tracker`)

```sh
git clone https://github.com/lobinuxsoft/tatu
cd tatu

cargo build --release -p tatu-tracker   # → target/release/tatu-tracker
cargo test --workspace
```

`target/` lives at the workspace root, not under `src-tauri/`.

To produce the Linux AppImage locally:

```sh
./build_appimage.sh                     # → dist/appimage/Tatu_<version>_x86_64.AppImage
```

## Launcher (Godot, `launcher/`)

Built separately from the tracker, via a Podman-based export pipeline — never through `cargo build`:

```sh
podman run --rm -v "$PWD/launcher:/srv" docker.io/barichello/godot-ci:4.7.2 \
  /srv/export.sh godot
```

The resulting Linux and Windows binaries get vendored into the tracker's Tauri bundle resources (`vendor/launcher/`), then copied onto a cartridge at prepare time by `install_launcher_binaries` (see [[Cartridge and Launcher]]).

## Project structure

```
tatu/
├── Cargo.toml                          # Workspace root
├── src-tauri/                          # tatu-tracker (Tauri 2 backend + commands)
│   └── src/
│       ├── cartridge/                  # Cartridge prepare/install pipeline
│       ├── drm/                        # DRM detection (Steam Store + PCGamingWiki)
│       ├── gog_account/                # GOG OAuth + owned-games lookup
│       ├── gog_download/               # GOG installer download
│       └── steam/                      # Steam VDF/appinfo parsing, exe resolution
├── frontend/                           # Plain ES modules, no bundler
├── launcher/                           # Godot 4.7 project, vendored onto cartridges
│   └── scripts/                        # GDScript launcher logic
├── crates/
│   ├── tatu-mem/                       # MemoryAccess trait + backend-agnostic primitives
│   ├── tatu-engine/                    # CE Auto-Assembler parser, assembler, executor
│   ├── cheat-runtime/                  # Linux ptrace backend
│   ├── cheat-mono-collector/           # Unity Mono/IL2CPP offset collector (proxy DLL)
│   └── ce-launcher/                    # Cheat Engine for Linux installer/launcher
└── build_appimage.sh                   # Local AppImage packaging
```
