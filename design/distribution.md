# Distribution design (phase 5)

Status: **implemented** (2026-12-11): all recommendations in §0 and the smaller choices; see §5 for the differences. It builds on the
[architecture](https://xfileconverter.github.io/xfc-docs/architecture/) (§11) and the launcher
design (`xfc-manager/DESIGN-launcher.md`, L9 and L10, which moved the native stub and runtime
updates here).

**Goal:** someone with no Python downloads one file or runs one command, and gets a working,
self-updating XFileConverter folder on Windows, macOS or Linux.

**Constraints decided by you (2026-12-11):** no code signing that costs money, needs private
data or a complicated procedure. Unsigned programs are fine; the OS may warn. Auto-discovery of
module repos is dropped (phase 4 is closed).

---

## 0. Decisions (to review)

| # | Topic | Problem | Recommendation |
|---|---|---|---|
| P1 | What we ship | The plan has three products: a portable bundle, an online installer (stub + uv, which bootstraps everything on first run), and OS installers (Inno Setup, `.pkg`). An online bootstrap needs the stub to download and unpack modules, which breaks "the stub has no logic". OS installers write outside the folder (Start menu, uninstall entries), and an unsigned `setup.exe` or `.pkg` gets the strongest OS warnings. | **Ship portable bundles plus one-line install scripts. No OS installers for now.** The bundle is a complete folder (launchers, uv, Python, core, manager, default modules and their environments). The install scripts download the bundle for the platform and unpack it. They play the role of the "online installer", and the bundle updates itself afterwards with `xfc modules update`. OS installers can come later if they're wanted. |
| P2 | Platforms | Each bundle has to be built on its own OS and CPU (the Python runtime and wheels such as Pillow's are native). | **Linux x86-64, Linux arm64, Windows x86-64, macOS arm64**, all on free GitHub runners for public repos. Windows arm64 and macOS x86-64 are added later if there's demand (Intel Mac runners are being retired). Linux bundles need glibc (not Alpine/musl), the same as uv's Python. |
| P3 | Native stub: where | `xfc-cli.cmd` works, but on Windows a `.cmd` has two flaws a real program doesn't: Ctrl+C asks "Terminate batch job (Y/N)?", and cmd parses the arguments again (quoting and `%`/`^` in file names are fragile). On macOS, a native binary must be signed at least ad hoc and, when downloaded through a browser, is blocked by Gatekeeper. A shell script has neither problem. | **The stub is built for Windows only** (`xfc-cli.exe`). Linux and macOS keep the `sh` script from phase 3. The `.cmd` stays as a fallback (Windows finds `.exe` first). This removes macOS signing from the picture entirely. |
| P4 | Native stub: language and behaviour | The stub must stay tiny and never need changes. | **Rust**, about 100–150 lines, no dependencies beyond `windows-sys`. It takes the folder from its own real path, reads `state/launch.ptr`, sets `XFC_ROOT`, and runs `python -I -c <launch shim> <core> <manager> -- <entry id> args`. Then it waits and passes the exit code on, with Ctrl+C left to the child and a job object so the child dies with it. Two builds per architecture: console (`xfc-cli.exe`) and windowed (for a future GUI entry point). |
| P5 | Which entry point a stub starts | The stub knows only its own file name (`xfc-cli.exe`). The scripts have the entry id written into them, but the stub binary is the same file for every entry point. | **`launch.ptr` gets one more line per entry point**, after the three paths: `entry xfc-cli entry.cli`. The manager writes these from the manifests it already reads, so the stub only looks up its own name. The `sh` and `.cmd` scripts read only the first four lines, so nothing else changes. |
| P6 | Getting the stub into a folder, and updating it | The manager writes the launcher files, but it has no stub binary to copy, and nothing updates a stub. | The stub binary is released by `xfc-launcher-stub` (GitHub release assets with sha256). It's stored once as `runtime/xfc-launcher.exe`, and `write_launchers` copies it to `<launcher>.exe` for every entry point on Windows. Updates go through **P7**. A running `.exe` is first renamed to `.old` (Windows allows that), and `.old` files are deleted at the next start. |
| P7 | Updating uv, the Python runtime and the stub (deferred from M3/L9) | They aren't modules (they don't come from module releases), but they need versions, verified downloads and an orderly switch. Which versions are safe should be decided centrally, not by every folder on its own. | **The registry decides:** a new file `xfc-registry/runtime.toml` names the uv version, the Python minor version (3.13) and the stub version, and the index publishes it. The manager compares it with the folder and reports these updates in `xfc modules check` like module updates. **uv:** downloaded from its GitHub release, sha256 checked, replaced under the manager lock (only the manager runs uv). **Python:** `uv python install` of the newest patch of the minor into a new `runtime/python-3.13.x/`. The pointer is switched like core: at the next start, when no other instance runs (the launcher re-execs, which already works). The old runtime is deleted by `gc` once nothing uses it, which needs **one core change**: instance files record the runtime. **Stub:** as in P6. A minor Python upgrade (3.13 → 3.14) rebuilds every environment and stays out of scope. |
| P8 | Code signing and OS warnings | Unsigned downloads get Windows SmartScreen ("Windows protected your PC") and macOS Gatekeeper warnings. Both are triggered by the download marker browsers put on files (Mark of the Web / quarantine). Free signing for open-source projects exists (SignPath Foundation), but it needs an application and identity checks. | **No signing.** The **install scripts are the recommended way**: `curl … \| sh` (Linux, macOS) and `irm … \| iex` (PowerShell) download without the browser's marker, so no warning appears. uv itself is installed this way. A manual browser download still works. The docs show how to get past the warning once: "More info → Run anyway" on Windows, and `xattr -dr com.apple.quarantine <folder>` (or System Settings → Privacy & Security) on macOS. Known risks: Windows Smart App Control (on new installs) and some antivirus programs may block unsigned executables, including the uv-provided `python.exe`. We document this and don't try to work around it. |
| P9 | Where the install scripts put things | The architecture says nothing is written outside the folder. A user still wants `xfc-cli` on the `PATH`. | Default folder: `%LOCALAPPDATA%\XFileConverter` on Windows and `~/.local/share/xfileconverter` on Linux/macOS. `--dir` (or `-Dir`) chooses any other folder. **Adding to the PATH is asked** (default yes; `--no-path` skips it): on Linux/macOS a symlink `~/.local/bin/xfc-cli` (the script resolves symlinks since phase 3); on Windows the folder is added to the user's `Path`. That's the only thing written outside the folder, it's done by the installer (never by XFileConverter itself), and the docs say how to undo it. An existing folder isn't overwritten: the script says to use `xfc modules update`. |
| P10 | Building and releasing bundles | A bundle contains the default modules as they are when it's built. Since every bundle updates itself, it doesn't need rebuilding after every module release. | New repo **`xfc-distribution`**: the install scripts, the bundle build, and a workflow per platform that runs `python -m xfc_manager init` from the public index into a clean folder. It then adds the stub (Windows), removes caches, logs and instance files, and packs a `.zip` (Windows) or `.tar.gz`. Each bundle is **smoke-tested on a fresh runner** with Python hidden from the `PATH` (plus a Debian container without Python for Linux): unpack, `convert`, `modules check`, move the folder, convert again. Releases are made by hand (`workflow_dispatch`) with tags `v0.x.y`, attach every bundle with `SHA256SUMS`, and the install scripts take the latest release. Bundles also contain the third-party license notices (Python, uv, Pillow). |

Smaller choices made without asking (say if you disagree):
- The install scripts are served from the `xfc-distribution` GitHub Pages site, at short URLs like `https://xfileconverter.github.io/xfc-distribution/install.sh` and `install.ps1`.
- `init` gets a `--bundle` mode: it records the folder for relocation as usual, skips the background update notice on the first run, and leaves out `cache/` (the uv cache is rebuilt on the first update).
- The scripts check the bundle's sha256 against `SHA256SUMS` before unpacking.
- `xfcdev.py` gets `bundle` (build a bundle locally) for testing.

---

## 1. Folder layout additions

```
<root>/
├─ xfc-cli                 ← sh launcher (Linux, macOS)       ┐
├─ xfc-cli.cmd             ← cmd launcher (Windows fallback)   ├ phase 3
├─ xfc-cli.exe             ← native stub (Windows)            ┘ new
├─ runtime/
│  ├─ uv(.exe)             ← replaced by the manager (P7)
│  ├─ xfc-launcher.exe     ← the stub template (Windows, P6)
│  └─ python-3.13.x/       ← a new dir per patch version (P7)
└─ state/launch.ptr        ← + "entry <launcher> <entry id>" lines (P5)
```

## 2. Changes per repo

| Repo | Change |
|---|---|
| `xfc-launcher-stub` (new) | The Rust stub (P4), built in CI for Windows x86-64 (later arm64), console and windowed. Tests: argv passing, exit codes, Ctrl+C, a missing or damaged pointer, a moved folder. Releases as assets with sha256. |
| `xfc-distribution` (new) | Install scripts (P8, P9), the bundle build and smoke tests (P10), Pages for the scripts. |
| `xfc-registry` | `runtime.toml` (P7), included in `index.json` (`"runtime"` key; the schema stays 1 because the field is new). |
| `xfc-manager` → 0.3.0 | Entry lines in `launch.ptr` (P5). Copying the stub, and the `.old` cleanup (P6). Runtime updates of uv, Python and the stub in `check_updates` / `update` / `gc` (P7). `init --bundle`. |
| `xfc-core` → 0.4.0 | Instance files record the runtime version, so `gc` keeps a runtime that is still in use (P7). |
| `xfc-cli` | `xfc modules check / update` show the runtime updates. Possibly no change, if they come back as ordinary `Update` entries. |
| `xfc-docs` | A new "Installing" page (scripts, manual download, OS warnings, uninstalling = deleting the folder and the PATH entry). Architecture §2, §10–§11 and §13 updated. |
| GitHub | Create `xfc-launcher-stub` and `xfc-distribution` (your go-ahead; you created repos before). |

## 3. Acceptance tests

- **Stub:** `xfc-cli.exe` behaves like the `.cmd`: same arguments, exit codes 0/1/70/75 passed on, restart works, Ctrl+C has no "Terminate batch job" prompt. Replacing a running stub (rename to `.old`) works.
- **Bundles:** on each platform's runner, with no Python on the `PATH`, the bundle unpacks anywhere, converts PNG→WebP, still works after the folder is moved, and `xfc modules update` installs a newer module.
- **Install scripts:** a fresh install on all four platforms, `--dir` and `--no-path`, and a refusal to overwrite an existing folder.
- **Runtime updates:** with an older uv and Python patch in a test folder, `xfc modules update` stages them; the next start switches Python, and `gc` removes the old one only after the last instance using it has ended.
- **Manual, by you, once:** a browser download on Windows and macOS shows the documented warning, and the documented way past it works.

## 4. Implementation order

1. Core 0.4.0 (runtime in instance files) and manager 0.3.0 (P5, P6, P7, `--bundle`), with tests; release.
2. `xfc-registry/runtime.toml` and the index.
3. `xfc-launcher-stub`: code, CI, first release.
4. `xfc-distribution`: bundle build + smoke tests, then the install scripts.
5. Docs; first distribution release `v0.1.0`; your manual check of the browser downloads.

## 5. Implementation notes (2026-12-11)

Where the implementation differs from the plan above:
- **No `init --bundle`.** `build/bundle.py` in `xfc-distribution` removes the build's caches, logs,
  lock and instance files itself. The first start on the user's machine sees a moved folder and
  repairs it quietly (logged at info level), and the background update check on the first run is
  kept: a bundle may be weeks old.
- **Releases are made by pushing a tag** `v0.x.y` (as in every other repo), not with
  `workflow_dispatch`: the tag ruleset lets only admins create `v*` tags, so a workflow couldn't
  create one.
- **The stub has no dependencies**, not even `windows-sys`: the four kernel32 calls it needs are
  declared by hand.
- **CI runs macOS separately** (`ci-macos.yml`, advisory), as in the module repos: macOS runners
  are scarce. The release workflow builds all four platforms.
- **Found by the smoke tests and fixed in the manager:** uv's minor-version link
  (`cpython-3.13-…`, a junction on Windows) broke the runtime install (0.3.1); Windows pipes use
  the ANSI code page, so entry points now run in UTF-8 mode, `-X utf8` (0.3.2); `init` records the
  version of the uv it copies (0.3.3).

## 6. Windows installer (2026-12-12)

P1 is revised for Windows: next to the bundle and the install scripts, every release ships
`xfileconverter-setup-windows-x86_64.exe`, an Inno Setup 7 installer (`installer/xfc.iss` in
`xfc-distribution`, built and smoke-tested by `installer.yml`).

- **It wraps the Windows bundle**, so the default modules are included and it works offline. The
  other converters and entry points of the registry (`modules.tsv`, below; written into
  `[Components]` at build time by `build/installer_modules.py`) can be picked; the folder's own `xfc-cli modules install … -y`
  installs them after the files are copied. The installer downloads nothing itself: resolving,
  checking and environments stay the manager's job.
- **Updates at install time:** `xfc-cli modules check --exit-code` (CLI 0.4.2: `0` up to date, `10`
  updates, `1` unreachable registry or only cached data). On `10` a dialog shows the CLI's list
  and asks; `/UPDATE=ask|yes|no` decides for silent installations. Updates run before the picked
  modules are installed, so these resolve against the newest core.
- **Per user, fresh installs only** (`PrivilegesRequired=lowest`, default
  `%LOCALAPPDATA%\XFileConverter`): the folder updates itself, so it must be the user's own, and an
  installer copying over a folder that has updated itself would put older files back. A new or
  empty folder is required because uninstalling deletes the whole folder (the manager adds files
  after the installation).
- **Written outside the folder:** the per-user uninstall entry and, if chosen, the user `Path`
  entry; the uninstaller removes both. Unsigned, so SmartScreen warns on a browser download; the
  PowerShell command stays the recommended way.
- A failed update or module download doesn't fail the installation: the Finished page lists the
  commands to run later, and the exit code is `100`.

## 7. Interactive install.sh (2026-12-12)

`install.sh` asks, in a terminal and in the style of `pacman` (`::` lines, `[Y/n]`, a numbered
selection with ranges, a summary and "Proceed with installation?"), for the folder (new or empty),
the PATH link and the modules to add; after unpacking it runs the same steps as the Windows
installer (first start, `modules check --exit-code` and a question, `modules install … -y`, exit
code `100` when an update or a module failed). Each option (`--dir`, `--path`/`--no-path`,
`--modules`, `--update`/`--no-update`) skips its question; without a terminal or with `--yes` the
defaults are taken, so scripted use is unchanged.

**One module list for both installers:** `build/bundle.py` writes `modules.tsv` (id, kind,
platforms, description of the non-default converters and entry points with a stable release) next
to the bundles from the index it already reads. It is a release asset, listed in `SHA256SUMS`;
install.sh fetches it before asking anything and offers the modules for its platform, and the
Windows installer's `[Components]` are generated from it. Releases without it (v0.2.0 and older)
skip the modules question.
