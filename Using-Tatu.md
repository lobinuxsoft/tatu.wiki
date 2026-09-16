# Using Tatu

Tatu reads the library you already own and keeps score. It is not a store and not a launcher: it never buys, downloads or starts a game.

## Setup

**1. Steam Web API key + Steam ID.** In *Settings*. The key is free and you generate it against your own account at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) — without it Steam won't answer which games you own, so nothing can sync. The Steam ID is detected automatically when the Steam client is installed. Both are stored locally, next to the rest of your data.

**2. Sync.** *Sincronizar* pulls your library: titles, hours played, genre, and whether the game issues trading cards. Only games you **already own** appear — there's no browsing, no wishlist, no catalogue. Each game then opens a detail panel with achievements, cards, a DRM classification (Steam Store + PCGamingWiki) and a HowLongToBeat estimate.

**3. Mark what you finished — or import it.** Tick games one at a time, or if you already keep a **collection in the Steam client** (say one called `TERMINADOS`), *Importar Terminados* marks every game in it as completed in one pass — the fast way in when you have hundreds of games already sorted. Collections are read from the Steam client's local database, so Steam must be installed and the account opened at least once on this machine.

**4. Non-Steam games are tracked separately.** The *Non-Steam* tab reads the shortcuts you added to the Steam client by hand (`shortcuts.vdf`) and lists them with their own progress counter. Steam knows nothing about these, so they have no hours, no achievements and no cards — which is why they aren't mixed into the main list. Filling in that missing data by hand is [#186](https://github.com/lobinuxsoft/tatu/issues/186).

**Other actions.** *Escanear tamaño* reads how much disk each installed game takes (local, fast). *Cargar DRM* queries Steam and PCGamingWiki to classify every uncached game — roughly a second each, so the first run is worth leaving to churn.

**Cheats** are Linux-only — see [[Architecture]].

## Where each field comes from

Tatu keeps no database of its own — every field is fetched from a different source at the time you ask for it, which is why some fail independently of the others.

| Field | Source | Requires |
|---|---|---|
| Library, hours played | Steam Web API (`GetOwnedGames`) | API key |
| Achievements | Steam Web API (`GetSchemaForGame` + `GetPlayerAchievements`) | API key + **public profile** |
| Trading cards | Scraped from your Steam Community gamecards page | **Public profile and inventory** |
| Badge art | Scraped from Steam Card Exchange | Nothing |
| Duration (Main / Main+Extra / 100%) | HowLongToBeat | Nothing — community-submitted times |
| DRM | Steam Store `appdetails` + PCGamingWiki | Nothing |
| Size on disk | The local Steam client's `libraryfolders.vdf` | Nothing, it's local |

Empty achievements or cards are almost always privacy rather than a bug: Steam answers **403** for a non-public profile, and Tatu surfaces that verbatim. Fix it under *Steam → Profile → Edit profile → Privacy* by setting **Game details** (and the inventory, for cards) to public.

Cards and badges are scraped from HTML, not read from an API, so a layout change upstream breaks them until Tatu is updated. Library, achievements and DRM go through real APIs and are stable.

## Where your data lives

One local file, alongside your API key. Tatu has no server and no account of its own — delete the folder and everything is gone. The exact path is shown in *Settings* and in the *Cómo funciona* tab.

Everything lives under the platform config dir — `$XDG_CONFIG_HOME` (`~/.config`) on Linux, `%APPDATA%` on Windows — in a `backlog-tracker/` subtree kept from the pre-rename days:

| Path | Contents |
|---|---|
| `backlog-tracker/state.json` | Library, completion flags, API key, caches |
| `backlog-tracker/cheat-tables/<app_id>/` | Imported `.CT` files (Linux only) |
| `backlog-tracker/trainers/<app_id>/` | Parsed cheat manifests (Linux only) |
| `backlog-tracker/active-hooks/` | Undo log of live code patches (Linux only) |
