# Roadmap and Status

Tatu is **early-stage and not yet production-ready**. The backlog tracker is usable day to day; the cheat runtime works but coverage varies by game and engine; the cartridge/launcher subsystem has a real v0.14.0 release behind it (Linux-verified, Windows build untested on real hardware as of that release).

## In flight

- **[#332](https://github.com/lobinuxsoft/tatu/issues/332) — Epic Games Store integration.** Owned games + downloads, `legendary` as the reference implementation. Next real coding task.
- **[#339](https://github.com/lobinuxsoft/tatu/issues/339) — DRM-free save sync.** Full design in [[Save Sync Design]]. Approved by design, no sub-issues written yet — awaiting go-ahead to start.
- **[#203](https://github.com/lobinuxsoft/tatu/issues/203) — Player-side launcher epic** (run cartridge games without Steam). Core mechanism (install-location awareness, shortcut creation, non-Steam launch) works and is live-verified on Linux. Remaining: [#207](https://github.com/lobinuxsoft/tatu/issues/207) (Windows execution path — run the Goldberg-patched exe directly) is not implemented, and [#209](https://github.com/lobinuxsoft/tatu/issues/209) (Steam shortcut + art for GOG games) is mechanism-complete but never tested on Windows.

## Other open issues

| # | Title |
|---|---|
| [#308](https://github.com/lobinuxsoft/tatu/issues/308) | Reuse an already-installed Steam Linux Runtime instead of always downloading from Valve |
| [#251](https://github.com/lobinuxsoft/tatu/issues/251) | Cartridge registration: `cartridge_id`, launcher hash, register/unregister UI |
| [#233](https://github.com/lobinuxsoft/tatu/issues/233) | Launcher: full media gallery — all trailers w/ playback, soundtrack, artbook |
| [#189](https://github.com/lobinuxsoft/tatu/issues/189) | Reach Steam's full-resolution trading card artwork |
| [#186](https://github.com/lobinuxsoft/tatu/issues/186) | Manual non-Steam game library — fill in data Steam cannot provide |

## Frozen — do not start without the user asking again

- **[#181](https://github.com/lobinuxsoft/tatu/issues/181) — Win32 cheat memory backend.** Would let cheats run on Windows. Frozen; see [[Architecture]] for why the current backend is Linux-only by construction.
- **[#135](https://github.com/lobinuxsoft/tatu/issues/135) — In-process `.so` cheat extension** (speedhack + big alloc + state, "Phase E"). Explicitly deferred.
- **[#128](https://github.com/lobinuxsoft/tatu/issues/128) — Native Linux CE runtime pivot epic.** The pivot itself already happened (this is the tracking epic, largely historical at this point) — the Wine-side bridge it replaced is gone, see [[Architecture]].

## Process note: why issues sit open after shipping

Because `Closes #N` only fires when a PR **containing that text** is the one that actually merges to `main`, and the real release flow is feature-branch → `development` (PR merge, has `Closes #N`) → `main` (separate auto-generated release-please promotion PR, does **not** carry `Closes #N`) — GitHub's auto-close never fires for `main`. Several fully-shipped issues have sat open for multiple sessions as a result before being manually audited and closed. Not fixed yet; a real process gap, not a one-off mistake.
