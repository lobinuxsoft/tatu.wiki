# Cartridge and Launcher

A **cartridge** is a removable drive Tatu formats and populates so a game library runs on any machine, without that machine needing Tatu installed. Two pieces make this work: the `cartridge/` module in `tatu-tracker` (prepares the drive) and the `launcher/` Godot project (runs from the drive).

## Preparing a cartridge (`src-tauri/src/cartridge/`)

| File | Role |
|---|---|
| `drives.rs` | Lists removable, non-fixed drives (`RemovableDrive`): device path on Linux, drive letter on Windows. Surfaces write-protect state, never sets it. |
| `format.rs` *(Linux only)* | Formats a drive as a cartridge via udisks2 `Block.Format` — no `sudo` needed. **No Windows equivalent yet** ([#194](https://github.com/lobinuxsoft/tatu/issues/194)): no verified, non-elevated, silent format API exists on Windows. |
| `marker.rs` | `.tatu-cartridge.json` — written once a drive is formatted. Deliberately holds **no paths**: Linux and Windows resolve the Steam library path for the same physical drive differently, so baking one in would go stale the moment the drive moves platforms. Owns `CartridgeApp`/`AppSource`, the per-app record. |
| `install.rs` | For Steam apps: builds the `steam://install/<app_id>` URL and lets Steam's own client do the download, EULA, and disk-selection — Tatu doesn't reimplement any of that. |
| `non_steam.rs` | For non-Steam/DRM-free apps: no content-system exists, so install is a plain recursive copy of the install root (from `shortcuts.vdf`'s "Start In", or a user correction). Sub-issue of the cartridge epic ([#236](https://github.com/lobinuxsoft/tatu/issues/236), part of [#203](https://github.com/lobinuxsoft/tatu/issues/203)). |
| `goldberg.rs` | Injects [gbe_fork](https://github.com/Detanup01/gbe_fork) (Goldberg Steam Emu) into DRM-free/cracked Steamworks games so achievements/cloud-emulation work off-cartridge. Also owns the `[user::saves] local_save_path` redirect — **narrow in scope**: only Steamworks-Cloud-emulated games, only within one machine's real Steam `userdata/`. Not the same mechanism as cross-machine save sync (see [[Save Sync Design]]). |
| `prepare.rs` | Runs DRM detection + Goldberg injection per app, reports `PrepareDrmResult` back to the UI (carries full `DrmInfo`, not just a preservability flag, so the main library's DRM cache gets fixed too, not just the cartridge marker). |
| `symlinks.rs` *(Linux only)* | Fixes udisks2 mount-option quirks that break symlinks Steam relies on. No Windows equivalent needed — Windows never routes NTFS through udisks2. |
| `runtime.rs` | Bundles a portable Proton runtime via [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) ([#206](https://github.com/lobinuxsoft/tatu/issues/206)) — adopted rather than reinvented, since it's the maintained tool Lutris/Heroic already use to replicate Steam's runtime container without the Steam client installed. |
| `launcher.rs` | Copies both Linux and Windows launcher binaries (Tatu's own vendored, CI-built Godot exports) onto the cartridge root alongside the marker and `runtime/`. Both platforms always land together — a cartridge doesn't know in advance which OS the destination machine runs. |
| `artwork_search.rs`, `assets.rs`, `usage.rs`, `drives.rs` | SteamGridDB artwork search/caching, cartridge screenshot/description fetch per source (Steam/GOG/non-Steam), and disk-usage accounting. |

## The launcher (`launcher/`, Godot 4.7 + GDScript)

Standalone binary that ships **on the cartridge**, not part of the tracker's own build. Runs on the target machine and only ever reads what the tracker already prepared — it never talks to Steam's Web API, GOG's API, or any network service of its own (`feedback_tatu_prepares_launcher_consumes`: prepare happens once on the tracker side, the launcher only consumes static state).

| Script | Role |
|---|---|
| `main.gd` | Entry point. Reads the cartridge marker, resolves install locations (`_resolved_exe_path`), drives the overall launch flow. |
| `game_card.gd` | UI card per game in the launcher's list. |
| `local_install_roots.gd` | Per-machine record of where a game actually got installed on *this* machine — never written to the cartridge itself, since install location is machine-local state (same "per-machine state never travels on the cartridge" rule later reused for `SteamShortcuts` and, in the save-sync design, for Syncthing device keys). |
| `steam_cef_client.gd` | Talks to the local Steam client's Chrome DevTools Protocol endpoint to drive install/shortcut actions through Steam's own UI. |
| `steam_library.gd` | Reads `libraryfolders.vdf` to register the cartridge as a Steam library on the current machine. |
| `steam_shortcuts.gd` | Creates non-Steam shortcuts (`shortcuts.vdf`) pointing at the resolved install path, so cartridge-installed non-Steam games show up in Steam like any other shortcut. `apply_shortcuts(client, cartridge_root, apps, resolve_exe)` takes a bound `Callable` back into `main.gd` to resolve the actual executable path per app. |
| `screenshot_gallery.gd` | Renders cached screenshots/artwork fetched ahead of time by the tracker. |

### CI build

The launcher binary is rebuilt via a Podman-based export pipeline (`docker.io/barichello/godot-ci:4.7.2`, `launcher/export.sh godot`) and vendored into the tracker's bundle resources — it is never built as part of `cargo build`.
