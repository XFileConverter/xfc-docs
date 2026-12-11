# Conventions

Rules every XFileConverter repository follows. CI enforces most of them. The reference
implementation of the manifest rules below is
[`xfc_core.manifest`](https://github.com/XFileConverter/xfc-core/blob/main/src/xfc_core/manifest.py)
(`python -m xfc_core.manifest validate`). CI runs it from the xfc-core release pinned in
[`.github/ci/core-ref`](https://github.com/XFileConverter/.github/blob/main/ci/core-ref).

## Names

| Kind | Module id | Repository | Python package |
|---|---|---|---|
| core | `xfc.core` | `xfc-core` | `xfc_core` |
| manager | `xfc.manager` | `xfc-manager` | `xfc_manager` |
| entrypoint | `entry.<name>` | `xfc-<name>` | `xfc_<name>` |
| converter | `conv.<name>` | `xfc-conv-<name>` | `xfc_conv_<name>` |
| format | `fmt.<name>` | `xfc-format-<name>` | `xfc_format_<name>` |
| library | `lib.<name>` | `xfc-lib-<name>` | `xfc_lib_<name>` |

- `<name>` is lowercase letters and digits separated by single dashes (`image-magick`).
- `project.name` in `pyproject.toml` equals the repository name.
- Entry point names that would collide with infrastructure repos are reserved: `core`, `manager`,
  `dev`, `docs`, `registry`, `module-template`, `launcher-stub`, `distribution`, `conv`, `format`, `lib`.

## Versions and releases

- Versions are `MAJOR.MINOR.PATCH`, optionally followed by a pre-release `a1`, `b1` or `rc1`.
  This is the SemVer shape written in PEP 440 syntax.
- `project.version` is static and the release tag must be exactly `v` + version.
- Pre-releases are published as GitHub pre-releases and form the **beta channel**.
- Breaking changes to what other modules use (core API, an internal format's data model) need a
  MAJOR bump (while versions are below 1.0.0: a MINOR bump). Dependants pin ranges like
  `"xfc.core" = ">=0.4,<1"`.
- **To release:** `./xfc-dev/xfcdev.py release <repo> <version>`. It bumps the version, commits,
  tags and pushes. The pushed tag runs the reusable
  [`release-module.yml`](https://github.com/XFileConverter/.github/blob/main/.github/workflows/release-module.yml),
  which:
  1. runs the tests;
  2. checks the tag against the version;
  3. exports `pylock.toml` from `uv.lock`;
  4. builds `module.zip`, `xfc-manifest.json` and `SHA256SUMS`;
  5. attests their provenance;
  6. publishes the GitHub release;
  7. tells the registry to rebuild its index.
- Only repository admins can push `v*` tags (enforced by a ruleset), because a tag ships an
  update to every user.

## Manifest reference (`pyproject.toml`, schema 1)

```toml
[project]
name = "xfc-conv-pillow"              # = repository name
version = "0.4.0"                     # static, = tag without the "v"
description = "Raster images via Pillow"
requires-python = ">=3.13"
dependencies = ["Pillow>=10"]         # runtime packages, installed into this module's own env.
                                      # Must be empty for core and manager (stdlib only).
                                      # Never list XFC modules here.

[tool.xfc]
schema = 1
id = "conv.pillow"
kind = "converter"                    # core | manager | entrypoint | converter | format | library
platforms = ["linux", "macos", "windows"]

[tool.xfc.requires]                   # other XFC modules, with version ranges
"xfc.core" = ">=0.4,<1"
"fmt.raster" = ">=0.1,<1"
```

### `[tool.xfc.converter]` (converters only)

| Key | Meaning |
|---|---|
| `entry` | `"package.module:Class"` inside this module's package. It is imported only in a worker process. |

### `[tool.xfc.entrypoint]` (entry points only)

| Key | Meaning |
|---|---|
| `launcher` | File name of the root launcher, e.g. `xfc-cli` |
| `target` | `"package.module:function"` that receives `argv` and returns an exit code |
| `windowed` | `true` for GUI programs (no console window) |

### `[[tool.xfc.formats]]`

Every module declares the formats it uses. Declarations from all installed modules are merged,
and nothing is registered centrally.

| Key | Meaning |
|---|---|
| `id` | Lowercase MIME type (`image/png`, `application/vnd.…`, `application/x-…`). Internal formats use `xfc/<name>`. |
| `internal` | `true` only for internal formats, which only `format` modules may define |
| `version` | Integer; required for internal formats, forbidden otherwise |
| `label`, `category` | Shown to users |
| `extensions` | Without the dot, lowercase. Not allowed for internal formats |
| `magic` | Signatures for detection, a list of **alternatives** (any one may match). Each is `{ offset, hex }`; in `hex`, `??` matches any byte and spaces are ignored. Not allowed for internal formats |
| `aliases` | Other MIME types meaning the same (`image/jpg`). Not allowed for internal formats |
| `parent` | "Is-a" relation (`application/geo+json` → `application/json`). Not allowed for internal formats |
| `streaming` | `true` if data of this format is transferred as a stream (audio, video) |
| `features` | What the format can carry (`alpha`, `layers`, …), used for loss warnings |
| `api` | Internal formats only: `"package.module:Class"`, the class that carries the format between processes (it implements `__xfc_dump__()` and `__xfc_load__(meta, buffers)`) |

Signature examples:

```toml
magic = [{ offset = 0, hex = "89504e470d0a1a0a" }]                  # PNG
magic = [{ offset = 0, hex = "52494646 ???????? 57454250" }]        # WebP: "RIFF", any size, "WEBP"
magic = [{ offset = 0, hex = "49492a00" }, { offset = 0, hex = "4d4d002a" }]   # TIFF, either byte order
```

A `format` module must define the internal format named after it (`fmt.raster` → `xfc/raster`).

### `[[tool.xfc.conversions]]` (converters only)

| Key | Meaning |
|---|---|
| `from`, `to` | Non-empty lists of format ids. Each `from × to` pair is one edge in the conversion graph |
| `cost` | Positive number (default 1). The planner minimises the total cost of a route |
| `options` | Per-job options of this conversion: an inline table of fields with the same spec as config fields (below), so they can be shown without importing the module |
| `streaming` | `true` if this converter consumes/produces streams |
| `preserves` | Features kept by this conversion |

A conversion that reads or writes an internal format (`xfc/<name>`) must list the module that
defines it in `[tool.xfc.requires]` (`"fmt.<name>" = ">=0.1,<1"`).

```toml
[[tool.xfc.conversions]]
from = ["xfc/raster"]
to = ["image/webp"]
cost = 1
[tool.xfc.conversions.options]
quality = { type = "int", default = 80, min = 1, max = 100, label = "Quality" }
lossless = { type = "bool", default = false, label = "Lossless" }
```

### `[tool.xfc.config]`

Persistent per-module settings, stored in `<root>/config/<module-id>.toml`.

```toml
[tool.xfc.config]
schema-version = 1          # bump when changing meaning; provide migrate_config()
[tool.xfc.config.fields]
default_quality = { type = "int", default = 90, min = 1, max = 100, label = "Default quality" }
backend = { type = "enum", choices = ["fast", "best"], default = "best", label = "Backend" }
```

Field types: `str`, `path`, `int`, `float`, `bool`, `enum` (needs `choices`). Fields need a
`default` and should have a `label`. Optional: `help`, `min` and `max` (numbers only), `secret`.

## Repository layout

Every module repo is generated from
[xfc-module-template](https://github.com/XFileConverter/xfc-module-template) and keeps
`.copier-answers.yml`, so template changes can be applied with `copier update`.

```
pyproject.toml      manifest + dev tooling config
uv.lock             committed; the release exports pylock.toml from it
src/<package>/      the module code (src layout)
tests/              pytest
.github/workflows/  ci.yml, ci-macos.yml and release.yml: thin callers of the org's reusable workflows
```

- **Development dependencies:** `xfc-core` is a dev-only dependency taken from git. At runtime the
  manager provides core, so it must not be in `project.dependencies`.
- **Lint:** ruff, line length 100, target Python 3.13.
- **Tests:** CI runs them on Linux, macOS and Windows with Python 3.13 and 3.14. macOS is
  **advisory**: its runners are scarce and often time out, so a macOS failure is a warning and never
  fails CI. macOS runs in its own workflow, `ci-macos.yml` (on pushes, pull requests and release
  tags), so a macOS job that never gets a runner can't turn CI or a release red. A release waits
  only for Linux and Windows.

## Organization setup (one-time, done by an org owner)

1. **Organization settings → Actions → General:**
   - Workflow permissions: *Read repository contents*.
   - Allowed actions: GitHub-made actions, actions from the org, plus `astral-sh/setup-uv@*`.
     setup-uv publishes only exact, immutable versions (no `@v10` tag), so workflows pin e.g.
     `astral-sh/setup-uv@v10.4.2` and Dependabot bumps it.
2. **`xfc-bot` GitHub App** (needed for cross-repo automation):
   1. Organization settings → Developer settings → GitHub Apps → *New GitHub App*. Use any
      homepage URL and turn webhooks off.
   2. Repository permissions: Contents *Read & write*, Pull requests *Read & write*,
      Metadata *Read*.
   3. Install it on the organization, for the repository `xfc-registry` only.
   4. Generate a private key.
   5. In organization settings → Secrets and variables → Actions, add, both with
      *Repository access: All repositories*:
      - variable `XFC_BOT_CLIENT_ID` = the app's **Client ID** (starts with `Iv`; the numeric
        App ID is deprecated in `actions/create-github-app-token`);
      - secret `XFC_BOT_PRIVATE_KEY` = the private key file's contents.

   Every module repo needs them, because the release workflow runs in the module repo, and
   new module repos keep appearing. That's why access is "All repositories". The app can only
   touch `xfc-registry`, and that repo's `main` requires pull requests (bot included), so a
   leaked key could at most propose a registry change. Secrets are never given to workflows
   from forks or Dependabot.

   Without the app, releases still work but don't notify the registry (it rebuilds hourly), and
   registry issue forms can't open pull requests.
3. **Per-repo settings:** `./xfc-dev/xfcdev.py apply-settings --all`.
4. **Reusable workflow version:** module repos call `XFileConverter/.github/...@v1`. After
   changing the workflows or CI scripts in `.github`, move the tag: `git tag -f v1 && git push -f origin v1`.
