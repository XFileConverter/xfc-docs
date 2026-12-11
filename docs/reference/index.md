# Reference

How to write modules against the real API of xfc-core 0.4. The [manifest
reference](../conventions.md#manifest-reference-pyprojecttoml-schema-1) lists every
`[tool.xfc]` key; these pages explain how the code behind them works. Start a module with
`./xfc-dev/xfcdev.py new-module` (see [Development](../development.md)): the template already
contains the manifest skeleton, the package, a first test and the CI workflows.

| Page | Contents |
|---|---|
| [Converters](converters.md) | The `Converter` class, jobs, options, progress, cancellation, errors, a complete example |
| [Formats](formats.md) | Internal formats (`xfc/<name>`), their API class and how they travel between processes |
| [Entry points](entrypoints.md) | Programs such as the CLI: how they start, the `Engine`, the manager API |
| [Libraries](libraries.md) | Shared code for other modules (`lib.*`) |
| [Module settings](config.md) | `[tool.xfc.config]`, reading settings at runtime, `migrate_config` |
| [Testing](testing.md) | The conformance suite, unit tests, CI |
| [API (xfc_core)](api.md) | Generated from xfc-core's docstrings |

## Module kinds

Every module is one repository with one `kind`. What a module may declare, and how it runs,
depends on its kind:

| Kind | Id | Provides | Runs as | Python packages |
|---|---|---|---|---|
| `core` | `xfc.core` | Format catalog, detection, planner, converter API, engine, worker protocol, settings, conformance suite | Imported first in every process | Standard library only |
| `manager` | `xfc.manager` | Install, update, rollback, environments, the launcher logic | A library for entry points and launchers | Standard library only |
| `entrypoint` | `entry.<name>` | A program the user starts (`[tool.xfc.entrypoint]`) | Its own process, started by the root launcher | Own environment |
| `converter` | `conv.<name>` | Conversions (`[tool.xfc.converter]`, `[[tool.xfc.conversions]]`) | Worker processes started by an engine | Own environment |
| `format` | `fmt.<name>` | One internal format `xfc/<name>` and its API class | Code on the path of the modules that require it | Standard library only, in practice (see below) |
| `library` | `lib.<name>` | Shared Python code | Code on the path of the modules that require it | Standard library only, in practice (see below) |

Rules the manifest validator enforces (`python -m xfc_core.manifest validate`):

- only `converter` modules declare `[tool.xfc.converter]` and `[[tool.xfc.conversions]]`;
- only `entrypoint` modules declare `[tool.xfc.entrypoint]`;
- only `format` modules define internal formats, and a format module must define the one named
  after it (`fmt.raster` → `xfc/raster`);
- `core` and `manager` have no `project.dependencies`;
- any kind may declare ordinary file formats (`[[tool.xfc.formats]]` with a MIME type) and its own
  settings (`[tool.xfc.config]`);
- every module except core should constrain `xfc.core` in `[tool.xfc.requires]` (a warning
  otherwise).

## What a process sees

Every process is started as `python -I -c "<boot shim>" <core src> <mode> <id>@<version>`
(`mode` is `worker`, `entry` or `check`). Boot then builds `sys.path` from the module's
requirements, so the import paths of a module are:

1. core's `src` (always first, so no module can shadow it);
2. the module's own `src`;
3. the `src` of every `format`, `library` and `manager` module it requires, transitively;
4. the module's own environment (`.venv`), if it has Python dependencies.

Requirements of other kinds (a converter requiring another converter, say) only constrain
versions; their code is not on the path. The environments of required formats and libraries are
never used, which is why their code should need nothing beyond the standard library (or ask the
requiring module to list the package in its own `project.dependencies`).

Converters, formats and libraries can be switched to a new version while another XFileConverter
process runs; that process keeps the versions it started with. Core, the manager and entry
points switch only when no other process runs (see [Managing modules](../modules.md#updates)).

## Versions in examples

Module versions stay below 1.0.0 for now, so requirements look like
`"xfc.core" = ">=0.4,<1"` and `"fmt.raster" = ">=0.1,<1"`. The pages here describe xfc-core
0.4.0.
