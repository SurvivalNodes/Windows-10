# Plugin Installer — a Blueprint extension for Pterodactyl

Plugin installer made by ROOT SUNNY SUNNY KUMAR ROOTSUNNYLAB.

Adds a **Plugin Installer** tab to every Minecraft server in the panel. It
detects what the server is running (Paper, Purpur, Spigot, Bukkit, Folia,
Fabric, Forge, NeoForge, Quilt, Velocity, BungeeCord, Waterfall), searches
Modrinth / Hangar / SpigotMC / CurseForge / GitHub Releases, and installs
the chosen file straight into `plugins/` or `mods/` — no SFTP, no manual
uploads.

---

## 1. Project overview

| | |
|---|---|
| **Identifier** | `plugininstaller` |
| **Framework** | [Blueprint](https://blueprint.zip) for Pterodactyl |
| **Backend** | PHP / Laravel (lives inside Pterodactyl's own app container) |
| **Frontend** | React / TypeScript (injected into Pterodactyl's client dashboard bundle) |
| **Install mechanism** | Wings' remote-file-pull endpoint (the same one behind the native "Fetch Remote File" button) |

The extension never talks to Modrinth/CurseForge/etc. from the browser —
all provider calls happen server-side in the Panel, so no external API
key or CORS exception is ever exposed to the client.

## 2. Architecture

```
Browser (React)                Panel (Laravel)                  External
─────────────────               ─────────────────                ────────
PluginInstallerContainer  ───▶  PluginInstallerController
   │  detect()                     │  ServerDetectionService  ──▶ Wings (file listing, fallback only)
   │  search()                     │  SearchAggregatorService ──▶ Modrinth / Hangar / SpigotMC /
   │  versions()                   │  VersionResolverService      CurseForge / GitHub
   │  install()                    │  InstallService          ──▶ Wings (POST /files/pull)
   ▼                               ▼
 result cards, version          normalised JSON
 picker, install button
```

* **Detection** never blocks the page — it runs once on mount and the UI
  falls back to a manual platform picker if it comes back empty.
* **Search** fans a query out to every source relevant to the detected
  platform (or whatever the admin/user manually selects), in parallel-ish
  fashion — each provider is wrapped in its own try/catch so one flaky
  source can't break the others.
* **Install** does not proxy the plugin's bytes through PHP. It resolves
  a direct download URL, then asks Wings to pull that URL straight into
  the server's volume. This avoids PHP memory/timeout limits on large
  mod files.

## 3. Final folder tree

```
PluginInstaller/
├── conf.yml                                  # Blueprint manifest
├── Components.yml                            # Registers the nav link + /plugins route
├── routes/
│   └── client.php                            # 4 authenticated client routes
├── resources/
│   ├── dashboard.css                         # Scoped premium dark theme
│   └── scripts/
│       └── components/
│           ├── nav/
│           │   └── PluginInstallerNavItem.tsx      # Sub-nav "Plugin Installer" link
│           └── server/plugininstaller/
│               ├── PluginInstallerContainer.tsx     # Page root
│               ├── types.ts                         # Shared TS types
│               ├── icons.tsx                         # Hand-rolled SVG icon set
│               ├── api/
│               │   └── pluginInstallerApi.ts         # HTTP client for the 4 endpoints
│               └── components/
│                   ├── Header.tsx
│                   ├── FiltersPanel.tsx
│                   ├── SearchBar.tsx
│                   ├── ResultsList.tsx
│                   ├── ResultCard.tsx                # includes the version selector
│                   ├── InstallModal.tsx              # progress + overwrite-conflict dialog
│                   ├── Toast.tsx
│                   ├── EmptyState.tsx
│                   └── LoadingSkeleton.tsx
└── app/Http/Controllers/Extensions/PluginInstaller/
    ├── PluginInstallerController.php         # detect / search / versions / install endpoints
    ├── Detection/
    │   └── ServerDetectionService.php
    ├── Providers/
    │   ├── ProviderInterface.php
    │   ├── ModrinthProvider.php
    │   ├── HangarProvider.php
    │   ├── SpigotProvider.php
    │   ├── CurseForgeProvider.php
    │   └── GitHubProvider.php
    ├── Services/
    │   ├── SearchAggregatorService.php
    │   ├── VersionResolverService.php
    │   └── InstallService.php
    └── Support/
        ├── PlatformEnum.php
        ├── CompatibilityMatrix.php
        └── ResolvesServer.php
```

Every PHP file lives under `app/Http/Controllers/Extensions/PluginInstaller/…`
even when it isn't a controller (services, providers, support classes).
This follows Blueprint's convention: the `requests.app` bind copies this
whole tree into Pterodactyl's `app/` directory and rewrites the
`{appcontext}` namespace placeholder to
`Pterodactyl\Http\Controllers\Extensions\plugininstaller`, so Composer's
existing PSR-4 autoloading picks up every class regardless of the
"Controllers" segment in the namespace — it's cosmetic, not functional.

## 4. How server detection works (`ServerDetectionService`)

Detection is a **weighted scoring system**, not a single lookup, because
no single Pterodactyl field reliably names the server software across
every egg author's conventions:

1. **Strong signal (weight 65):** the egg name and nest name — most eggs
   are literally named "Paper", "Fabric", "NeoForge", etc.
2. **Medium signal (weight 30):** the startup command and resolved
   startup environment variables (e.g. `SERVER_JARFILE=purpur.jar`).
3. **Weak signal (weight 10):** the Docker image tag.
4. **Fallback (only if every platform scores 0):** Wings is asked to
   list the server's root directory, and known jar filenames
   (`paper.jar`, `fabric-server-launch.jar`, `velocity.jar`, …) are
   matched directly. This costs one extra daemon round-trip so it's
   only used as a last resort.
5. **Still nothing:** the API returns `platform: "unknown"` with
   `confidence: 0`, and the UI shows the manual platform selector
   instead of an error.

Minecraft version detection is separate and best-effort: it looks for
`MINECRAFT_VERSION` / `MC_VERSION` / `SERVER_VERSION` / `VERSION`
environment variables, then falls back to a regex over the startup
command and egg name.

Every accessor in this service is wrapped in its own try/catch. A
Pterodactyl version that renamed a relation or removed a field degrades
to "signal unavailable" rather than a 500 error.

## 5. How each provider works

All providers implement `ProviderInterface::search()` and
`::getVersions()` and return plain arrays in a common shape (documented
at the top of `ProviderInterface.php`), so the aggregator and frontend
never need to know which source a result came from beyond its `source`
field.

| Source | Auth needed | Notes |
|---|---|---|
| **Modrinth** | No | Default source for everything. Uses the `facets` search API filtered by `project_type` (mod/plugin) and `loaders`. |
| **Hangar** | No (public read) | PaperMC's own registry — best signal-to-noise for Paper/Purpur/Folia/Velocity/Waterfall. Skipped entirely for Fabric/Forge/NeoForge/Quilt. |
| **SpigotMC** | No | SpigotMC has **no official API**. This uses the community-run [Spiget](https://spiget.org) mirror. Premium and "external-hosted" resources come back as metadata-only (`supports_direct_install: false`) with a "View on SpigotMC" link, because no public API can download those. |
| **CurseForge** | **Yes** — set `CURSEFORGE_API_KEY` | Get a free key from [console.curseforge.com](https://console.curseforge.com). Without a key, this provider silently reports itself unavailable rather than breaking the search. |
| **GitHub Releases** | No (optional `GITHUB_TOKEN` for higher rate limits) | Fallback source: searches repos mentioning "minecraft", reads `.jar` assets off releases. Best for niche/self-hosted plugins not on the big three. |

## 6. How the install flow works (`InstallService`)

1. Resolve the target version — either the specific `version_id` the
   user picked, or `"latest"`, which asks `VersionResolverService` for
   the newest version whose `game_versions`/`loaders` match the server
   (falling back to the newest version with *any* downloadable file if
   nothing matches exactly, flagged as "compatibility uncertain").
2. Compute the destination directory from the platform
   (`PlatformEnum::installDirectory()` → `plugins/` or `mods/`).
3. Sanitize the filename (strip anything that isn't
   alphanumeric/`.`/`_`/`-`, force a `.jar` extension).
4. List the destination directory via Wings; if the filename already
   exists and the caller didn't pass `overwrite: true`, return a
   `409 conflict` response instead of installing — the frontend then
   shows the overwrite-confirmation modal.
5. Call `DaemonFileRepository::pull()` (Pterodactyl's existing Wings
   client used by the native "Fetch Remote File" feature) so **Wings**,
   not the Panel's PHP process, downloads the file straight into the
   server's volume.

> **Caveat:** `DaemonFileRepository::pull()`'s exact parameter names
> have shifted slightly across Pterodactyl versions. If your panel
> throws a "Wings rejected the download" error mentioning an unknown
> parameter, open `InstallService.php` and adjust the `$params` array
> in the `pull()` call to match your version's signature — the
> semantics (destination directory, target filename, overwrite) are
> stable even where key names differ.

## 7. Build & install instructions

You need Blueprint already patched onto your Pterodactyl panel. See
<https://blueprint.zip/guides/admin/extensions> if it isn't yet.

### Option A — install as a finished package

```bash
# From this project's parent directory:
cd PluginInstaller
zip -r ../plugininstaller.blueprint .          # package it yourself...
# ...or use Blueprint's own packager, see Option B.

# Then, on your Pterodactyl host:
cp plugininstaller.blueprint /var/www/pterodactyl/
cd /var/www/pterodactyl
blueprint -install plugininstaller
```

### Option B — develop it with Blueprint's own tooling (recommended)

```bash
cd /var/www/pterodactyl
blueprint -init                     # creates .blueprint/dev
# Copy every file from this project into .blueprint/dev/, overwriting
# the generated conf.yml with the one in this project.
blueprint -build                    # applies it to your panel
```

Repeat `blueprint -build` every time you change a file during
development. When you're happy with it:

```bash
blueprint -export                   # produces plugininstaller.blueprint
# add "expose" to also get a temporary download link:
blueprint -export expose
```

### Required environment variables

Add these to your Panel's `.env` (only `CURSEFORGE_API_KEY` is required
for that specific source — everything else works with zero
configuration):

```env
CURSEFORGE_API_KEY=your-key-from-console.curseforge.com
GITHUB_TOKEN=ghp_optional_for_higher_rate_limits
```

Then `php artisan config:clear` so the Panel picks them up.

## 8. Testing

1. Install the extension, then open any Minecraft server → you should
   see **Plugin Installer** in the sub-navigation next to Console/Files.
2. Confirm the detected-platform chip in the header matches the
   server's actual egg. Test with at least one Paper server and one
   Fabric/Forge server to see both the "plugin" and "mod" default
   states.
3. Search a well-known project (`EssentialsX` on a Paper server,
   `Sodium` on a Fabric server) and confirm results appear from
   multiple sources with working version dropdowns.
4. Install a small plugin, confirm it shows up in the Files tab under
   `plugins/` (or `mods/`), and that the "Open file manager"/"Restart
   server" quick actions in the success toast work.
5. Re-install the same plugin to confirm the overwrite-conflict modal
   appears and works both ways (Cancel vs Overwrite).
6. Temporarily unset `CURSEFORGE_API_KEY` and confirm CurseForge shows
   as an unavailable/disabled source chip instead of erroring the whole
   search.
7. Search something that only exists as a premium SpigotMC resource
   and confirm it renders a "View on SpigotMC" link instead of a broken
   Install button.

## 9. Limitations & source-specific caveats

* **SpigotMC** has no official API. Premium and externally-hosted
  resources cannot be auto-downloaded through any public API — this is
  a platform limitation, not something a future update to this
  extension can fix. The UI is designed to make that obvious rather
  than hide it.
* **CurseForge** requires a free API key. Some older CurseForge files
  have distribution disabled by their author (`allowModDistribution:
  false`); those come back with metadata but no `download_url`, same
  as SpigotMC's premium case.
* **Install progress steps** (Fetching metadata → Resolving version →
  Downloading → Saving → Done) are optimistic client-side staging
  around a single synchronous API call, not literal server-sent
  progress events — Wings doesn't currently expose a progress stream
  for file pulls over the client API. If your Wings version adds one,
  `InstallService`/`PluginInstallerContainer` are the two places to
  wire it up.
* **Server detection** is heuristic. Heavily customized eggs with
  generic startup commands and no environment variable naming
  `SERVER_JARFILE`/`MINECRAFT_VERSION` may fail to auto-detect — the
  manual platform selector always remains available as a fallback.
* **Blueprint API surface**: this project was built against
  Blueprint's publicly documented `conf.yml`/`Components.yml`/custom
  client-router APIs. A couple of internals (the exact client-route
  URL prefix, and the precise shape Blueprint passes the `{server}`
  route parameter in) aren't fully pinned down in the public docs at
  the time of writing — `pluginInstallerApi.ts`'s `BASE` constant and
  `ResolvesServer.php` are written defensively so a small mismatch is a
  one-line fix rather than a rewrite. Confirm the real route prefix
  with `php artisan route:list | grep plugininstaller` after your first
  `blueprint -build` and adjust `BASE` in
  `api/pluginInstallerApi.ts` if it differs.
