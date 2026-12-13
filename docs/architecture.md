# XFileConverter architecture

## Overview
XFileConverter is a universal file converter in Python where **everything is a separately versioned, separately released module**: core, manager/updater, entry points (the CLI for now; others such as a GUI can be added later the same way), and one module per converter. Every module has its own GitHub repo under one organization. Modules install into their own subdirectories, update from GitHub Releases, declare their own Python dependencies and have their own config. You extend the system by **only editing a registry**. The program is **portable**: it runs from wherever the user puts it. It must also be distributable as executables without losing modularity.

Guiding principles:
1. **Core and manager use only the standard library** (plus small vendored pure-Python libraries such as `packaging`). The code that installs and repairs modules must never depend on the package system it manages.
2. **Declared metadata is separate from code.** Formats, conversions, dependencies and config are declared in each module's manifest. The system can plan, search and render UIs without importing modules.
3. **Use existing standards:** SemVer, GitHub Releases, `pyproject.toml`, MIME types, PEP 751 locks, and `uv` for environments.
4. **No absolute paths anywhere.** Everything is resolved relative to the install root at runtime.

---

## 1. Organization & repositories

GitHub organization [`XFileConverter`](https://github.com/XFileConverter):

| Repo | Kind | Purpose |
|---|---|---|
| `xfc-core` | library | Format model, converter API, conversion planner, worker protocol, module context/config API, manifest schema, root discovery |
| `xfc-manager` | library | Updater and module manager in one module. Registry/GitHub client, version tracking, install/uninstall, staged updates and activation, rollback, building environments with `uv`, generic launcher logic |
| `xfc-cli` | entrypoint | The CLI. Also exposes `xfc-cli modules …` and `xfc-cli config …` |
| `xfc-format-<name>` | format | Defines one internal format: spec, stdlib-only Python API, conformance tests (§7b) |
| `xfc-conv-<name>` | converter | One repo per converter (e.g. `xfc-conv-pillow`, `xfc-conv-ffmpeg`, `xfc-conv-pandoc`) |
| `xfc-registry` | infra | Registry source files, CI that builds `index.json`, and a web viewer on GitHub Pages |
| `xfc-launcher-stub` | infra | Tiny native launcher for Windows, `xfc-cli.exe` (§11) |
| `xfc-module-template` | infra | GitHub *template repo* for new modules, with pyproject, CI and tests already set up |
| `xfc-distribution` | infra | Builds the portable bundles and serves the install scripts ([Installing](installing.md)) |
| `xfc-dev` | infra | Workspace tool: clone all repos, scaffold/publish modules, release, repo settings |
| `xfc-docs` | infra | This documentation |
| `.github` | infra | Org-wide **reusable workflows** (`release-module.yml`, `test-module.yml`) and issue templates |

Module IDs: `xfc.core`, `xfc.manager`, `entry.cli`, `conv.pillow`, …

A future entry point (GUI, tray app, web UI…) is just another `entrypoint`-kind repo plus a registry entry.

## 2. Installed layout — portable, root = where the user put it

**Root discovery:** the launcher resolves its own real path, and that directory is the root. The root is then passed to every child process (`XFC_ROOT`). Nothing is written outside the root: no OS registry entries, no fixed paths, no environment setup needed. Installers may *suggest* a default location, but the program doesn't care where it lives. The root can be moved, copied to a USB stick, and so on; see "Relocation" in §8. `installed.json` stores only relative paths.

```
<root>/
├─ xfc-cli                        ← root launcher for entry.cli: sh script (Linux, macOS)
├─ xfc-cli.exe, xfc-cli.cmd       ← Windows: the native stub (§11), and a cmd script as fallback
├─ runtime/
│  ├─ uv(.exe)
│  ├─ xfc-launcher(w).exe         ← Windows: the stub (console, windowed), copied to every <launcher>.exe
│  └─ python-3.13.x/              ← uv-managed CPython (versioned dir; installed.json points at it)
├─ modules/
│  ├─ xfc/core/1.3.0/src/                     ← stdlib-only, no venv
│  ├─ xfc/manager/2.1.0/src/
│  ├─ entry/cli/1.5.0/{src/, .venv/, pyproject.toml, pylock.toml}
│  ├─ conv/pillow/0.4.0/{src/, .venv/, …}
│  └─ conv/pillow/1.5.0/{…}       ← staged next version, sitting beside the active one
├─ config/<module-id>.toml        ← per-module config (survives updates)
├─ config/sources.toml            ← custom registries and module sources (§6)
├─ config/secrets.toml            ← tokens for secret:NAME references (mode 0600)
├─ data/<module-id>/              ← per-module persistent data
├─ cache/{uv/, downloads/, jobs/, <module-id>/}
├─ state/
│  ├─ installed.json              ← versions: active + staged + previous, runtime pointer (§4)
│  ├─ manager.lock                ← held during every manager operation
│  ├─ index-cache/                ← cached registry indexes + ETags
│  ├─ config-backup/              ← configs saved before a config-schema upgrade (§9)
│  ├─ launch.ptr                  ← python, core src, manager src the launchers start, + entry lines (§10)
│  ├─ instances/<pid>-<token>.instance.{lock,json}  ← running instances + their versions (§9)
│  └─ restart/<launcher token>.json  ← restart requests (§10)
└─ logs/
```

**Each version gets its own directory.** This is what makes updating safe while the program is running: a new version is built *next to* the one in use, and switching to it ("activation") only changes a pointer in `installed.json`.

## 3. Module contract (manifest = `pyproject.toml`)

Each repo is a normal Python project. XFC metadata goes in `[tool.xfc]`.

```toml
[project]
name = "xfc-conv-pillow"
version = "0.4.0"                       # must equal the git tag (CI enforces)
requires-python = ">=3.13"
dependencies = ["Pillow>=10", "pillow-heif>=0.16"]   # the module's own packages

[tool.xfc]
id = "conv.pillow"
kind = "converter"                      # core | manager | entrypoint | converter | format | library
requires = { "xfc.core" = ">=1.0,<2" }
platforms = ["windows", "linux", "macos"]

[tool.xfc.converter]
entry = "xfc_conv_pillow.plugin:PillowConverter"     # imported lazily, inside a worker

[[tool.xfc.formats]]                    # §7
id = "image/webp"
extensions = ["webp"]
magic = [{ offset = 0, hex = "52494646 ???????? 57454250" }]   # alternatives; ?? = any byte
label = "WebP image"

[[tool.xfc.conversions]]
from = ["image/png", "image/jpeg", "image/webp", "image/heic"]
to   = ["image/png", "image/jpeg", "image/webp"]
cost = 1
[tool.xfc.conversions.options]          # per-job options, declared inline (no import needed)
quality = { type = "int", default = 90, min = 1, max = 100, label = "Quality" }

[tool.xfc.config]                       # per-module persistent config (§6)
schema-version = 1
[tool.xfc.config.fields]
default_jpeg_quality = { type = "int", default = 90, min = 1, max = 100, label = "Default JPEG quality" }

# entrypoint modules instead have:
# [tool.xfc.entrypoint]
# launcher = "xfc-cli"        # name of the root launcher file
# target = "xfc_cli.main:run"
# windowed = false
```

**Converter API (in `xfc-core`)**: an abstract `Converter` with
- `probe() -> Availability`: checks e.g. that the `ffmpeg` binary or a codec is present;
- `convert(job, progress) -> Result`.

Job options and module config both use a **declarative schema** (types, defaults, ranges, enums, labels). Entry points render them generically: the CLI as `--opt key=value` flags, a future GUI as forms. Entry points never need to know anything specific about a converter.

**Converters run in worker subprocesses.** A worker is `runtime/python -I -c "<boot shim>" <core src> worker conv.pillow@0.4.0` (see §8), and it talks JSON lines over stdio (`probe`, `run`, `progress`, `cancel`, `result`). This gives:
- dependency isolation (conflicting package versions across converters are fine);
- crash isolation and cancel;
- a running process never holds files of a version it isn't using.

Core plans conversions from manifests alone, without importing converter code.

**How file data moves: paths, not bytes.** The stdio channel only carries small JSON control messages. File content never goes through it.
- The host creates a job temp dir `cache/jobs/<job-id>/`. The worker receives an absolute input path and an output path inside the job dir (or an output *dir* for converters that produce several files).
- The worker opens and writes the files itself, then replies with `result {outputs: [...]}`. The host validates the result (exists, non-empty, format detection matches the target) and moves it to the user's destination with an atomic rename (or copy + rename across filesystems). An interrupted job never leaves a half-written file at the destination.
- In a multi-hop route, each intermediate file goes into the job dir and is the next worker's input. On success, cancel or crash, the host deletes the job dir.
- Input from stdin / output to stdout (`xfc-cli convert - -t png`) is spooled to a temp file by the host by default. Converters that set `streaming = true` in the manifest get pipe paths/handles instead.
- To keep the protocol safe, the worker immediately moves the protocol onto a duplicated stdout file descriptor (fd) and points `sys.stdout` and fd 1 at stderr. Stray prints from libraries or native code then can't corrupt the JSON stream.
- Cancel: send `cancel`, then terminate the worker after a timeout, then remove the job dir.
- Large in-memory transfer (shared memory) is deliberately not used. File paths are simpler, work for every library (most only accept paths), and cost nothing extra because the data has to be read from and written to disk anyway.

**Adding a converter means adding a registry entry.** The repo follows the template, and nothing else in the system changes.

## 4. Versions & releases

**Each repo controls its own releases.** Pushing a tag `vX.Y.Z` triggers the org's reusable `release-module.yml` workflow:
1. Run tests plus the core **conformance suite** (`xfc_core.testing`: manifest valid, probe works, sample conversions succeed).
2. Check that the tag equals `project.version`.
3. Generate `pylock.toml` (PEP 751, via `uv lock` + `uv export --format pylock.toml`) so installs are reproducible.
4. Upload release assets: `module.zip`, `xfc-manifest.json` (the normalized manifest, readable without downloading the zip) and `SHA256SUMS`.
5. Optionally attach a build-provenance attestation.
6. Send a `repository_dispatch` to `xfc-registry` so the index refreshes immediately.

GitHub pre-releases become a **beta channel**. Modules constrain `xfc.core` with a version range; core also exports `PROTOCOL_VERSION`, which host and worker compare in their handshake.

**Installed state** lives in `state/installed.json`, written atomically (temp file + rename) under a file lock. Per module it records:
- `active`: version, tag, source, repo, sha256, lock hash;
- `staged`: same fields, or null;
- `previous`: kept for rollback;
- `pinned`, `channel`, `installed_at`.

**Remote versions** come from the aggregated registry `index.json` (§5), which is one request. Custom or private repos that aren't in an index are read with `GET /repos/{o}/{r}/releases`. Both use **ETag conditional requests**, and a `304` doesn't count against rate limits.

## 5. Central registry (`xfc-registry`)

- **Source of truth:** one file per module, `modules/<id>.toml`, with id, kind, repo, description, tags, `default` (install on first run), platforms, deprecated and maintainers.
- **PR CI:** validates the schema, checks that the repo exists and its latest release manifest is valid, and lints format declarations (§7).
- **Automatic index build:** runs hourly, on `repository_dispatch` from module releases, and on every merge. It produces `index.json` on GitHub Pages containing:
  - the registry entries;
  - each module's latest N releases (asset URLs, sha256, manifest);
  - an aggregated catalog of formats and conversions.
- **Viewing and editing beyond a raw file:**
  - a static **web viewer** on Pages: searchable table, per-module pages, and a "which module converts X → Y?" lookup;
  - a GitHub **Issue Form** "Register / update module": an Action parses it and opens the PR for you;
  - `xfc-cli modules search / info` in the CLI.

## 6. Per-module config, custom sources & tokens

**Every module has its own config:** `config/<module-id>.toml`, stored outside the versioned dirs so it survives updates.
- Core gives each module a `ModuleContext` with `ctx.config` (validated against the module's `[tool.xfc.config]` schema, with defaults filled in), `ctx.data_dir`, `ctx.cache_dir` and `ctx.log`.
- When `schema-version` increases, the module's optional `migrate_config(old, from_version)` hook runs the first time the new version loads its config. Before activating such a version, the manager saves the old file in `state/config-backup/`, and `rollback` restores it.
- The CLI offers generic `xfc-cli config list | get | set <module-id> <key> [value]`.
- `xfc-cli modules uninstall` keeps config and data unless you pass `--purge`.

**Custom sources live in `config/sources.toml`.** The manager's own settings stay a normal module
config in `config/xfc.manager.toml` (`channel`, `check_interval_hours`, `github_token`,
`verify_attestations`, `official_index`). Lists of tables don't fit the flat config schema, so the
sources have their own file, edited with `xfc-cli modules source …` or by hand:

```toml
[[registry]]                      # the official registry is implicit, priority 0
name = "company"
index = "https://raw.githubusercontent.com/acme/xfc-registry/main/index.json"
priority = 10
token = "env:ACME_GH_TOKEN"       # env:… | file:… | keyring:… | secret:…

[[module]]                        # add or override a single repo, no index needed
id = "conv.pillow"
repo = "me/xfc-conv-pillow-fork"
channel = "beta"
token = "keyring:github-me"
```

The default GitHub token (raises the rate limit, needed for private repos) is the manager setting
`github_token`, e.g. `xfc-cli config set xfc.manager github_token env:XFC_GITHUB_TOKEN`.

- **Merge rule:** registries load in ascending priority, then single `[[module]]` entries. A **duplicate id replaces the whole entry**; new ids are appended. `installed.json` records each module's source, so its updates keep coming from the override.
- Overriding `xfc.core`, `xfc.manager` or an entry point requires `confirm_core_override = true` on the `[[module]]` entry; another registry can't replace them.
- Private assets are downloaded through the API asset URL with `Accept: application/octet-stream` and the token.
- A token is always a **reference**, never the token itself: `env:NAME`, `file:PATH`, `keyring:NAME` (if the optional `keyring` package is importable) or `secret:NAME` (`config/secrets.toml`, mode `0600`, written by `xfc-cli modules secret set NAME`). A reference that can't be resolved is an error, never a silent anonymous request.
- A `path:` source (`xfc-cli modules link ./xfc-conv-foo`) gives an editable install for development.

## 7. Formats without a central list

- **A format's identity is its MIME type.** MIME is an external, already standardized namespace: `image/png`, `application/vnd.*`, and `application/x-…` for everything else. Because the namespace isn't ours, we don't need to own a list.
- Each module declares the formats it uses: extensions, magic-byte signatures, label, category, `aliases` (e.g. `image/jpg`), and an optional `parent` "is-a" link (e.g. `application/geo+json` → `application/json`).
- At runtime, core **merges the declarations of all installed modules** into one catalog. Extensions and signatures are combined, and the richest label wins.
- **Detection order:** magic bytes, then extension, then the parent chain.
- Variants (codec, compression, page size) are **options**, not separate formats.
- **Conversion graph:** nodes are formats and edges are declared conversions weighted by `cost`. Dijkstra finds multi-hop routes (e.g. `docx → pdf → png`), with temp files between the hops.
- The registry index carries a **derived** catalog. It isn't authoritative, but it lets the CLI suggest "install `conv.pillow` to convert HEIC → JPG". Registry CI warns when two modules declare the same format in conflicting ways.

## 7b. Internal formats (intermediate representations)

**Purpose:** with N input formats and M output formats, converters no longer need N×M direct pairs. A converter can be just a *decoder* (file → internal) or just an *encoder* (internal → file). These are the simplest possible converters to write, and the planner chains them automatically: `heic → [raster] → webp`.

**Definition: no central list.** Each internal format is owned by a new module kind, **`format`**, e.g. repo `xfc-format-raster`, id `fmt.raster`:
- Its manifest declares `[[tool.xfc.formats]] id = "xfc/raster", internal = true, version = 1`.
- It contains:
  - the **spec** (the data model);
  - a tiny **stdlib-only Python API** (dataclasses with `meta` + named buffers);
  - optional helpers (e.g. `to_numpy()`, used only if numpy is present);
  - **conformance tests** that converters run in CI.
- Converters that use it declare `requires = { "fmt.raster" = ">=1.0,<2" }`. At boot it is put on the path like core: one copy, no venv.
- The format declaration names the class that carries it between processes: `api = "xfc_format_raster:Raster"`. The class implements `__xfc_dump__() -> (meta, buffers)` and `__xfc_load__(meta, buffers)`.
- The format is SemVer'd like any module. A breaking change needs a MAJOR bump; converters pin a range, and since only one version of a format module is active in a root, the manager's resolver holds back an update that would break a converter (see [Formats](reference/formats.md#versioning)).
- Where a good open standard exists, the format module adopts it rather than inventing one:

| Internal format | Contents |
|---|---|
| `xfc/raster` | width, height, channels / mode, bit depth, ICC profile, frames/pages, EXIF/XMP, pixel buffers |
| `xfc/vector` | pages of normalized SVG (standalone, HTML-embeddable) + size, title ([`fmt.vector`](https://github.com/XFileConverter/xfc-format-vector)) |
| `xfc/document` | rich-text tree; adopting the pandoc JSON AST is recommended |
| `xfc/table` | Apache Arrow IPC (zero-copy, schema included) |
| `xfc/audio` | PCM buffers + sample rate / channel layout; streamed |
| `xfc/video` | raw frame stream + audio stream; streamed |

**Planner rules:**
- `internal = true` formats are **never** a source or target of a user request.
- They are never detected from files.
- They can only appear as intermediate nodes in the graph.
- Direct file→file edges are still allowed and win when their cost is lower, e.g. a lossless re-mux.
- Format modules may declare *features* (alpha, layers, styling…). Converters declare which features they keep, so the planner can warn: "route drops metadata".

**Converter API extension:** a job's input or output may be an **object** instead of a path. A decoder implements `convert(job, progress)` and returns a `Raster` object. An encoder receives `job.input` already as a `Raster` object. The converter never deals with transport; core handles it.

**Transport between processes: nothing goes to disk in the normal case.** Every internal object is serialized as *JSON metadata + named binary buffers*:
1. **Same module, both hops → fused.** The planner runs both hops in one worker and passes the Python object directly: zero copies, zero serialization. Example: decoding and encoding are both done by `conv.pillow`.
2. **Different modules, sized data (images, tables, documents) → shared memory.**
   - The producer writes the buffers into `multiprocessing.shared_memory` segments named `xfc-<job>-<n>`, created with `track=False`, which needs Python ≥ 3.13.
   - It sends only `{meta, buffers: [{name, shm, offset, size}]}` over the control channel.
   - The consumer attaches and reads in place (`memoryview` / `numpy.frombuffer`): zero copies.
   - The **host owns the lifetime**: it unlinks segments after the consumer finishes, and its cleanup step deletes leftover `xfc-<job>-*` segments after a crash.
3. **Streaming kinds (audio/video, or anything larger than a configured threshold) → pipe.**
   - Both workers run at the same time, connected by a named pipe that the host creates: a FIFO on POSIX, `\\.\pipe\xfc-<job>` on Windows. The worker still just gets a path, as in "paths, not bytes" (§3).
   - The data is framed as a sequence of `meta + buffers` chunks.
   - Memory use stays bounded no matter how long the video is.
4. **Fallback → memory-mapped file** in the job dir. It's used when shared memory is unavailable or too small, e.g. `/dev/shm` is limited to 64 MB in Docker. The OS page cache usually keeps it in RAM anyway.

The transport is chosen per hop by core, based on fusion, the format's `streaming` flag, the data size and the platform. The converter code is the same in every case.

*Implementation order:* core 0.x ships fused hops and the file fallback (buffers written as files in the job dir); shared memory and pipes follow as drop-in transports, with no change to converter code.

## 8. Python environments with shared packages

**`uv` is the engine**, so there's no hand-written package store:
- **One venv per module version** (`modules/<kind>/<name>/<ver>/.venv`). Each module has fully isolated dependency sets.
- **Each package is downloaded and stored once.** `UV_CACHE_DIR=<root>/cache/uv` is on the same filesystem, so uv **hardlinks** files from its cache into each venv (on macOS it uses clonefile). Every module still has its own package list.
- Each venv is installed from the module's shipped `pylock.toml` (`uv pip sync`), falling back to resolving `[project.dependencies]`. A module without Python dependencies gets no venv. uv runs with `UV_NO_CONFIG=1` and no inherited `UV_*` variables, so a user's own uv settings can't change what gets installed.
- **Venvs serve only as package containers and are never executed.** Every process is started as `runtime/python -I -c "<boot shim>" <core src> entry|worker <module>@<ver>`. With `-I`, Python never adds a script's or the current directory to `sys.path`, and core isn't installed into the runtime, so `-m xfc_core.boot` couldn't find core. The three-line shim puts the chosen core's `src` on `sys.path` (computed at start, never stored) and calls `xfc_core.boot.main()`. A host starts its workers with its own core, so both always speak the same protocol. The boot step:
  - runs `site.addsitedir(<that venv's site-packages>)`, which also processes `.pth` files;
  - adds the module's `src` and the active core `src` to the path.

  This keeps everything **relocatable**, because paths are computed from the root at start. It also means core exists once and doesn't need `.pth` links.
- **Relocation:** if the root moves, nothing breaks: every stored path is relative, venvs are never executed (so their absolute `pyvenv.cfg`/script paths don't matter), and the runtime is relocatable. `installed.json` stores the last-seen root; `repair` updates it. Moving the root to another filesystem turns hardlinks into copies.
- Every version gets its own venv. Its files come from uv's cache as hardlinks, so rebuilding one takes well under a second and needs no network (no venv copying).
- `xfc-cli modules gc` removes unused versions, backups and the stale uv cache.

## 9. Manager = updater + module manager (a library)

Public API, used by entry points and the launcher:
- `check_updates(ids=None) -> list[Update]`. Cheap (ETag-cached), safe to call at any time and from a background thread. Each `Update` carries id, from/to versions, changelog URL, whether it needs a restart, and dependants.
- `stage(plan, progress) -> StageResult` (the plan comes from `plan_install(specs)` / `plan_update(ids)`; `install(specs)` and `update(ids)` do plan + stage + activate in one call). Applies updates **without disturbing the running instance**. Per module it:
  1. downloads;
  2. verifies sha256, and the build attestation if `verify_attestations` is on (needs the `gh` CLI);
  3. extracts to a **new version dir**;
  4. builds that version's venv;
  5. checks it in a fresh process with the versions it would run with (core's boot mode `check`; converters are also probed);
  6. marks it `staged` in `installed.json`.

  The files of the active version are never touched.
- `activate(ids|all_staged, live_ok=False)`. Flips `staged` → `active` (atomic pointer change); the old active version becomes `previous`. With other instances running, only converters, formats and libraries are activated, and only with `live_ok=True` (running processes keep their own snapshot of versions, see below); core, the manager and entry points stay staged until no other instance runs.
- `restart(argv=None, resume_state=None)`. See §10.
- `install(ids)`, `uninstall(ids)`, `rollback(id)`, `pin`, `verify()`, `repair()`, `gc()`, `link(path)`, `search()`, `info()`.
- **Resolver:** picks the newest release in the channel that satisfies all `requires` constraints, the platform and the runtime's Python. Formats, libraries, core and the manager exist in one active version per root, so the constraints of every active module must hold together. It searches depth-first, newest first, and backtracks on conflict. An update that would break a dependant first tries to update the dependant too, and is otherwise held back with the reason. Pinned and linked modules never change.
- **Version snapshot per process:** every entry process registers in `state/instances/` (its snapshot, plus a lock file it holds for its whole life; an instance is alive exactly when that lock is held, so crashes and reused pids can't fool it). The workers a process spawns use that same snapshot, so core and the worker protocol always match. `gc` never deletes a version that any live instance lists.
- **Entry points get the manager** by requiring it (`requires = { "xfc.manager" = ">=1.0,<2" }`); boot puts its `src` on the path like a format module's.

## 10. Update flow (decided by the entry point) & launchers

**Update flow** (the entry point is in control):
1. The entry point calls `manager.check_updates()` whenever it likes: at start in the background, on `xfc-cli modules check`, and so on.
2. The entry point picks which updates to apply, based on its own config policy and/or by asking the user.
3. The entry point calls `manager.stage(chosen)`. New versions are built beside the running ones, so nothing in use changes.
4. The entry point decides when they take effect:
   - **now, without restart:** call `activate([...converters], live_ok=True)`. New conversions use the new version.
   - **now, with restart:** call `manager.restart(argv, resume_state)`.
   - **on next start:** do nothing. The launcher activates staged versions before the next start.
5. `xfc_manager.restart(argv, resume_state)` writes `state/restart/<launcher token>.json` (argv plus optional resume state) and exits with code **75**. The launcher, which is the parent process, sees code 75 *and* its restart file, activates everything staged, and relaunches the entry point; `xfc_manager.resume_state()` gives the new process the resume state. A bare 75 without the file is passed through, and more than 5 restarts a minute stop with an error. If there's no launcher parent (e.g. a dev run), `restart()` starts the root launcher detached and then exits.

**The CLI's policy:** `xfc-cli modules check` lists updates; `xfc-cli modules update [ID…]` stages them and activates converters, formats and libraries at once, core, manager and the CLI only when no other instance runs (otherwise at the next start). Every `check_interval_hours` (default 24, `0` = never) other commands check in the background; when updates exist, a command run in a terminal asks once per new version whether to install them (CLI setting `ask_to_update`), otherwise it prints one line. Nothing is installed without a yes.

**Root launcher** (generic logic in `xfc_manager.launch`; the entry module's manifest only provides `launcher` + `target`):
0. The launcher file (script or stub) finds the root from its own real path, reads `state/launch.ptr` (a header line, then the interpreter, core `src` and manager `src`, relative to the root, then one `entry <launcher> <entry id>` line per entry point for the stub) and runs `python -I -c "<launch shim>" <core src> <manager src> -- entry.cli …args` with `XFC_ROOT` set. The launcher files contain no versions, so they never change on updates; the manager rewrites `launch.ptr` with every change of `installed.json`.
1. `entry.cli --xfc-launcher status|rollback ID|activate|repair` runs a launcher command, which works even when the entry point is broken.
2. Register the launcher as an instance (`module = "launcher"`), *then* look for others, so of two simultaneous starts at least one defers. If the root moved (§8), run `repair`.
3. If **no other instance is running** and the manager lock is free right now, activate staged versions and `gc` versions nothing uses (without pruning uv's cache); a Python runtime left behind by an earlier update is removed the same way. Otherwise leave them staged; the next start tries again.
4. If that changed `launch.ptr` (core, manager or runtime), start the launcher again with the new code (POSIX `exec`; on Windows the old launcher waits and passes the exit code on).
5. Start the entry point: `runtime/python -I -X utf8 -c "<boot shim>" <core src> entry entry.cli@<ver> -- …args` with `XFC_LAUNCHER=<launcher token>`, then wait (Ctrl+C reaches the child directly; SIGTERM/SIGHUP are forwarded). The entry's instance records the launcher as its `parent`, and `others_running()` leaves out the caller's own launcher.
6. On exit code 75 with a restart file, go to step 3 and relaunch with the stored argv. On exit code **70** (boot's code for an uncaught exception or a target that can't be imported) after the entry point, core or the manager was activated within 24 h, offer `rollback` (on a terminal it asks; otherwise it prints `xfc-cli --xfc-launcher rollback ID`). Every other code is passed through.

**The files the running process holds** are only ever replaced through version dirs:
- the root launcher files never change on updates (versions are in `launch.ptr`). `cmd.exe` reads a running `.cmd` by byte offset, so the `.cmd`'s Python line ends with `& call exit /b %%ERRORLEVEL%%` (parsed before Python starts); replacing an older `.cmd` puts an `exit /b` exactly where the old one resumes. When the native stub is updated, a running `.exe` is first renamed to `.old` (rename is allowed while it runs, overwrite isn't), then the new file is written; `.old` files are deleted at the next start.
- the Python runtime is upgraded as a new `runtime/python-X.Y.Z/` dir; the pointer is switched at a start when no other instance runs, and `gc` deletes the old dir once no running instance uses it (instance files record their interpreter).

**Runtime updates.** The registry's `runtime.toml` (published in `index.json` under `"runtime"`) names the uv version, the Python minor version and the stub version. `check_updates` reports them as `runtime.uv`, `runtime.python` and `runtime.stub`, and they are staged and activated like modules: uv (sha256 from the index) and the stub are swapped at once; Python gets the newest patch of the minor version that the folder's uv knows. A new minor version (3.13 → 3.14) would rebuild every environment and isn't done automatically.

## 11. Building executables while staying modular

**Freeze only the bootstrap, never the modules:**
- **`xfc-launcher-stub`** is a small native program (Rust), used on **Windows** only, where a `.cmd` asks "Terminate batch job (Y/N)?" on Ctrl+C and parses arguments again.
  - The same binary serves every entry point: it reads its own name (`xfc-cli.exe`), finds the root next to itself, looks up its entry id in `state/launch.ptr`, sets `XFC_ROOT` and runs `<python> -I -c "<launch shim>" <core src> <manager src> -- entry.cli …args`, exactly like the scripts (§10). It waits, passes the exit code on, leaves Ctrl+C to the child, and a job object ends the child with it.
  - It has no other logic, so it almost never changes. Updates come through `runtime.stub` (§10). It is not code-signed (decided: no paid certificates or identity procedures).
  - Linux and macOS keep the `sh` script: no native binary there, so no signing questions on macOS either.
- **`xfc-distribution`** builds, per platform (Linux x86-64 and arm64, Windows x86-64, macOS arm64), a **portable bundle** (`.zip` on Windows, `.tar.gz` elsewhere): CI runs `python -m xfc_manager init` from the public registry into a clean folder (runtime, uv, core, manager, default modules and their environments, the stub on Windows), removes caches and logs, and adds the third-party license notices. Each bundle is smoke-tested on a fresh runner without Python. Releases are tagged `v0.x.y`.
- **Install scripts** (`install.sh`, `install.ps1`, served from the `xfc-distribution` Pages site) download the bundle, check its sha256, unpack it, and optionally add it to the `PATH`. They download without the browser's "from the internet" mark, so unsigned programs get no OS warning. See [Installing](installing.md).
- **Windows installer** (Inno Setup, `xfileconverter-setup-windows-x86_64.exe`; recommended on Windows): wraps the Windows bundle, lets the user pick modules (installed by the folder's `xfc-cli`), installs per user into a new or empty folder, and writes only its uninstall entry and the optional `Path` entry outside the folder. It is unsigned, so SmartScreen warns once. `install.sh` asks the same questions in the terminal. There is no macOS `.pkg`. A minimal macOS `.app` wrapper is only needed for future GUI entry points. Avoid AppImage/Flatpak, because their read-only images conflict with self-update.

## 12. Development workflow
- Start a new converter from `xfc-module-template` + `copier` in one command.
- An `xfc-dev` script clones all repos side by side and creates a dev root that links every checkout (the same `path` source `xfc-cli modules link` writes), giving editable installs across repos.
- A real root is created with `python -m xfc_manager init ROOT`: it copies uv in, installs the runtime, core, manager and every `default = true` module, and writes the launcher scripts.
- Each repo's workflows are a ~5-line call into the `.github` reusable workflows, so CI is identical everywhere.

## 13. Phased roadmap
0. **Foundations:** org, reusable workflows, template repo, registry skeleton.
1. **Core:** format model and catalog merge, detection, graph planner, `Converter` API, option/config schema, `ModuleContext`, `boot`, worker protocol, conformance suite. Plus `conv.pillow` and a minimal CLI running from a dev checkout.
2. **Manager:** index/GitHub client with ETags, custom sources and tokens, `installed.json`, resolver, uv venvs, the `check_updates / stage / activate / rollback` flow, relocation handling, `init` and a minimal launcher.
3. **Launcher:** root discovery, instance tracking, restart (exit code 75), activation at start, self-update via re-exec.
4. **Registry automation:** index builder, Pages viewer and Issue Form flow (done in phases 0–1). Auto-discovery of repos was dropped: a module is registered by a PR or the Issue Form.
5. **Distribution** (done): the Windows stub, portable bundles for four platforms, install scripts, updates of uv, the Python runtime and the stub. Executables stay **unsigned**: no paid certificates or identity checks; the install scripts avoid the OS warnings, a manual download gets them once. Design: `xfc-docs/design/distribution.md`.

## Acceptance tests (per milestone)
- **Core:**
  - Unit tests: format merging, detection (magic vs extension), multi-hop routes, config schema validation and migration.
  - The conformance suite passes for `conv.pillow`.
  - PNG→WebP works through a worker.
- **Manager:** integration tests against a local HTTP fixture serving a fake `index.json` plus release assets.
  - Staging while a fake instance is running leaves its version dir untouched.
  - A sha256 mismatch aborts without any change.
  - Two modules with conflicting deps both work.
  - Hardlink/inode checks prove shared packages exist only once on disk.
  - A custom source with a duplicate id overrides the official entry.
  - A private repo works with a token.
- **Launcher:**
  - stage + `restart()` → the new version runs with the same args;
  - stage with no restart → the next start activates it;
  - two instances running → activation is deferred;
  - killing the process during staging → the active version is intact;
  - moving the root folder → it still runs;
  - on Windows, updating core and the manager while `xfc-cli.cmd` runs works; replacing a running stub `.exe` (rename to `.old`) works.
- **Registry (key modularity test):** a PR adding `modules/conv.foo.toml` passes CI. After merge, `xfc-cli modules install conv.foo` works with **no change in any other repo**.
- **Distribution:** on fresh Windows, macOS and Linux runners (Linux: a Debian container) with no Python on the `PATH`, each bundle installs through its install script, converts PNG→WebP, checks for updates, passes exit codes and odd arguments (spaces, `%`) on, and still works after the folder is moved; an existing folder is never overwritten.

## Defaults
Python 3.13+ runtime managed by uv (needed for `SharedMemory(track=False)`) · Rust for the native stub · stable/beta channels via GitHub pre-releases · CLI is the only entry point for now.
