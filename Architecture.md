# Architecture

Tatu has two halves that run on different machines and never talk to each other over a network: the **tracker** (Tauri desktop app, where you manage your library) and the **cartridge/launcher** (a portable Godot binary that ships on the removable drive itself and runs on whatever machine the cartridge is plugged into).

See [[Cartridge and Launcher]] for the second half in detail. This page covers the crate layout and where the cheat runtime fits.

```
┌──────────────────────────────┐
│        tatu-tracker          │   Tauri 2 + vanilla ES modules
│  Steam library · .CT import  │   Also owns: cartridge prepare/install,
│  cheat toggles · undo log    │   DRM detection, GOG/EGS account linking
└──────────────┬───────────────┘
               │
        ┌──────▼───────┐
        │ tatu-engine  │   CE Auto-Assembler parser + x86_64 assembler
        └──────┬───────┘   + executor.  OS-agnostic.
               │
        ┌──────▼───────┐
        │  tatu-mem    │   MemoryAccess trait, AOB scan, pointer chains,
        └──────┬───────┘   CE address expressions.  OS-agnostic.
               │
   ┌───────────┴────────────┐
   │                        │
┌──▼─────────────┐   ┌──────▼──────────┐
│ cheat-runtime  │   │   tatu-win      │   #181, not written yet
│ ptrace backend │   │ Win32 backend   │
└────────────────┘   └─────────────────┘
```

## Component roles

| Component | Role |
|-----------|------|
| **tatu-tracker** (`src-tauri/`) | Desktop app. Steam library view, `.CT` import, per-game cheat toggles, orphan recovery UI, **and** the cartridge/DRM/prepare pipeline (`src-tauri/src/cartridge/`, `src-tauri/src/drm/`, `src-tauri/src/gog_account/`, `src-tauri/src/gog_download/`, `src-tauri/src/steam/`). The frontend under `frontend/` is plain ES modules — no bundler, no framework. |
| **tatu-mem** | Backend-agnostic memory primitives: `MemoryAccess` trait, AOB pattern scan, pointer-chain walk, typed read/write, CE address-expression parser. |
| **tatu-engine** | Backend-agnostic CE Auto-Assembler engine: script parser, x86_64 assembler (`iced-x86`), executor state machine. |
| **cheat-runtime** | Linux cheat backend. `process_vm_readv`/`writev`, `ptrace` attach + POKEDATA, region enumeration from `/proc/<pid>/maps`, ELF symbol lookup, codecave allocator, freeze worker, orphan-hook persistence. |
| **cheat-mono-collector** | Proxy DLL dropped next to a Unity game so Proton loads it; reports Mono/IL2CPP class and field offsets back over a loopback socket. |
| **ce-launcher** | Installs and launches [Cheat Engine](https://www.cheatengine.org/) for Linux — for authoring the `.CT` tables Tatu consumes. |
| **launcher/** (Godot 4.7, GDScript) | The standalone binary vendored onto every cartridge. Reads the cartridge's own game list and Steam CEF client state, applies non-Steam shortcuts, resolves install locations. Runs on the target machine, not the one running the tracker — **zero network dependency on the Godot side** by design (`feedback_tatu_prepares_launcher_consumes`: the tracker prepares everything ahead of time, the launcher only consumes it). |

## Cheats: Linux-only, by construction

The cheat runtime is built on `ptrace`, `process_vm_readv`, `/proc/<pid>/maps` and ELF symbol lookup — none of which exist on Windows. `tatu-mem` and `tatu-engine` above it are OS-agnostic; what's missing is the Win32 sibling of `cheat-runtime`, tracked in [#181](https://github.com/lobinuxsoft/tatu/issues/181) (currently frozen, not being worked on). Until it lands, the Windows tracker build doesn't register cheat commands at all and the Cheats tab isn't rendered.

The Wine-side bridge (`tatu-bridge`, `tatu-launcher`, `tatu-proto`) described in earlier revisions of the README was removed in [#128](https://github.com/lobinuxsoft/tatu/issues/128) — a Proton game is a normal Linux process from the kernel's point of view, so the whole Win32 detour bought nothing `ptrace` didn't already give directly.
