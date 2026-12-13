# Entry points

An entry point is a program the user starts: the CLI today, a GUI or tray app later. It parses
the user's request, converts through core's [`Engine`](#the-engine) and, if it wants to, manages
modules through the [manager](#using-the-manager). It knows nothing specific about any converter:
formats, routes and options all come from the installed modules' manifests.
[xfc-cli](https://github.com/XFileConverter/xfc-cli) is the reference implementation
(`src/xfc_cli/main.py`, `src/xfc_cli/modules.py`).

## Manifest

```toml
[tool.xfc]
schema = 1
id = "entry.cli"
kind = "entrypoint"
platforms = ["linux", "macos", "windows"]

[tool.xfc.requires]
"xfc.core" = ">=1.0,<2"
"xfc.manager" = ">=1.0,<2"     # only if it uses the manager

[tool.xfc.entrypoint]
launcher = "xfc-cli"
target = "xfc_cli.main:run"
windowed = false
```

| Key | Meaning |
|---|---|
| `launcher` | File name of the root launcher the manager writes for this entry point: `<root>/xfc-cli` (sh script) on Linux and macOS, `xfc-cli.exe` (native stub) and `xfc-cli.cmd` on Windows. Lowercase letters, digits and dashes. |
| `target` | `"package.module:function"` inside this module's package. Called with the arguments. |
| `windowed` | `true` for GUI programs. On Windows the launcher is then made from the windowed stub, so no console window opens. |

The id `entry.<name>` must not collide with infrastructure repositories (`core`, `manager`,
`dev`, `docs`, `registry`, …; see [Names](../conventions.md#names)).

## How it starts

1. The user runs `<root>/xfc-cli …`. The launcher file finds the root from its own location,
   reads `state/launch.ptr` and starts the manager's launcher logic with `XFC_ROOT` set.
2. The launcher activates staged updates if nothing else runs, then starts the entry point:
   `runtime/python -I -X utf8 -c "<boot shim>" <core src> entry entry.cli@<version> -- …args`,
   with `XFC_LAUNCHER` set to its token.
3. Boot sets up the import paths (core, your `src`, required formats, libraries and the manager,
   your environment), sends `logging` to `<root>/logs/<module id>.log` (level `XFC_LOG_LEVEL`,
   default `INFO`), registers the process as a running instance, sets
   `sys.argv = [launcher, *args]`, imports `target` and calls `target(args)`.
4. The return value becomes the exit code.

```python
def run(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(prog="xfc-example")
    args = parser.parse_args(argv)
    ...
    return 0
```

| Outcome | Exit code |
|---|---|
| `target` returns an int (or `None`) | that code (`None` = 0) |
| `target` raises `XfcError` | 1; `xfc: <message>` on stderr |
| `target` raises `SystemExit` or `KeyboardInterrupt` | passed through |
| `target` can't be imported or raises anything else | **70**; the traceback goes to stderr and the log. Within 24 hours of an update of the entry point, core or the manager, the launcher offers a rollback. |
| `xfc_manager.restart()` | **75**: the launcher activates staged versions and starts the entry point again |

Catch the errors you can explain (most are `XfcError` subclasses) and return 1 yourself, as the
CLI does; leave real bugs uncaught so the crash code reaches the launcher.

The launcher handles `--xfc-launcher …` as its first argument itself (`status`, `rollback ID`,
`activate`, `repair`), so the entry point never sees it.

In development, run an entry point from the dev root without a launcher:

```sh
./xfc-dev/xfcdev.py dev-root
./xfc-dev/xfcdev.py run -e entry.example -- --help
```

## The root

```python
from xfc_core.root import Root

root = Root.from_env()          # from XFC_ROOT; StateError if it is missing
```

[`Root`](api.md#xfc_core.root.Root) knows every path of the
[installed layout](../architecture.md#2-installed-layout-portable-root-where-the-user-put-it):
`config_file(id)`, `data_dir(id)`, `cache_dir(id)`, `logs_dir`, … Store paths with
`root.relative(path)` and read them back with `root.resolve(text)`, so the root stays movable.

## The engine

[`Engine`](api.md#xfc_core.engine.Engine) is the host side of conversions: detection, planning,
worker processes, validation and placing the output.

```python
import threading
from pathlib import Path

from xfc_core.engine import Engine, ProgressEvent
from xfc_core.errors import NoRouteError, XfcError
from xfc_core.root import Root


def show(e: ProgressEvent) -> None:
    if e.overall is not None:
        print(f"{e.overall:.0%} step {e.step + 1}/{e.steps} [{e.module}] {e.message or ''}")


cancel = threading.Event()        # set() it from another thread (a Cancel button) to stop
with Engine(Root.from_env()) as engine:
    report = engine.convert(
        Path("photo.png"),
        "webp",                   # format id, alias or extension
        Path("out/"),             # a file, an existing directory, or None (next to the input)
        options={"quality": "80"},
        on_progress=show,
        cancel=cancel,
    )
    print(report.outputs, report.route, report.warnings)
```

`Engine(root, snapshot=None, python=None)` reads the installed modules (the active versions at
that moment), builds the format catalog and the conversion graph, and deletes job directories
left behind by crashed processes. Use it as a context manager, or call `close()`: that stops its
worker processes. Keep one engine for a session: each module's worker is started once and
reused, and each module is probed once.

### `convert()`

```python
engine.convert(src, target, dest=None, *, source=None, options=None, overwrite=False,
               exclude=(), via=(), on_progress=None, cancel=None) -> ConversionReport
```

| Parameter | Meaning |
|---|---|
| `src` | Input file. Relative paths are taken from the caller's working directory. |
| `target` | Target format: id (`image/webp`), alias (`image/jpg`) or extension (`webp`, `.webp`). An ambiguous extension raises `UnknownFormatError`. |
| `dest` | Output file; an existing directory or `None` (the input's directory) gets `<stem>.<first extension>`. Several outputs become `<stem>-1.<ext>`, `<stem>-2.<ext>`, … |
| `source` | Skip detection and treat the input as this format |
| `options` | `{key: text}` as the user typed them; see [how options are split](converters.md#options) |
| `overwrite` | Replace existing output files (otherwise `OutputError`) |
| `exclude` | Module ids the route must not use |
| `via` | Module ids the route must use |
| `on_progress` | Called with a [`ProgressEvent`](api.md#xfc_core.engine.ProgressEvent) (`step`, `steps`, `fraction`, `message`, `module`, `overall`), in the thread that called `convert()` |
| `cancel` | A `threading.Event`; once set, the running step is cancelled and `convert()` raises `Cancelled` |

The result is a [`ConversionReport`](api.md#xfc_core.engine.ConversionReport): `input`,
`detection`, `target`, `route`, `outputs` (where the files ended up), `warnings`, `seconds`.
Outputs are moved into place only after the whole route succeeded; on failure or cancel the job
directory is deleted and the destination is untouched.

Reading from stdin or writing to stdout is the entry point's job: the CLI spools stdin to a
temporary file and copies the output file to stdout.

### Errors

All are in [`xfc_core.errors`](api.md#xfc_core.errors) and derive from `XfcError`:

| Error | When |
|---|---|
| `DetectionError` | The input can't be read or no module recognises it |
| `UnknownFormatError` | The target (or `source`) is not a known id, alias or extension, or is ambiguous |
| `NoRouteError` | No route; `source`, `target`, `reachable` and `can_reach_target` help to explain why (the CLI asks the manager which registry module would help) |
| `UnavailableError` | Routes exist, but only through modules whose probe failed here |
| `OptionError` | An option no step of the route accepts, or a value that doesn't parse |
| `OutputError` | The output exists already, is missing, empty or of the wrong format |
| `ConversionError` | A converter raised; `module`, `type_name`, `traceback` |
| `WorkerCrashed`, `ProtocolError` | A worker died or spoke another protocol version |
| `Cancelled` | The `cancel` event was set |
| `StateError` | The root or `installed.json` is unusable |

### Formats, routes and options for a UI

```python
engine.catalog                      # Catalog: every format of the installed modules
for f in engine.catalog:            # Format: id, label, category, extensions, internal, …
    ...
engine.catalog.find("jpg")          # by id, alias or extension
engine.detect(Path("photo.png"))    # Detection: format, method ("magic", "extension", "hint"), candidates
engine.graph.reachable("image/png") # formats a PNG can be converted to
route = engine.plan("image/png", "image/webp")      # Route; probes the modules it uses
for step in route.steps:                            # Edge: module, version, source, target, cost
    step.options.describe()                         # option fields: name, type, default, label, …
```

`Schema.describe()` returns plain dicts (`name`, `type`, `default`, and `label`, `help`, `min`,
`max`, `choices`, `secret` when set), enough to render a form or `--help` text. Skip internal
formats (`f.internal`) when offering targets; `engine.convert()` refuses them.

## Settings

An entry point gets no `ModuleContext` passed in. To read its own
[settings](config.md), build one from the snapshot:

```python
from xfc_core.context import ModuleContext
from xfc_core.modules import ModuleSet
from xfc_core.state import Snapshot

import xfc_example  # your package; pass its migrate_config if it has one

me = ModuleSet.load(Snapshot.from_env(root)).get("entry.example")
ctx = ModuleContext(root, me.manifest, getattr(xfc_example, "migrate_config", None))
ctx.config["some_setting"]
```

To show or change the settings of *any* module, as `xfc-cli config` does, use the functions in
[`xfc_core.config`](api.md#xfc_core.config) with that module's manifest:
`load_config(root, manifest)`, `set_value(root, manifest, key, text)`,
`reset_value(root, manifest, key=None)`, and mask secret fields with
`manifest.config.fields.redact(values)`.

## Using the manager

The manager (`xfc.manager`) is a library for entry points. Require it in `[tool.xfc.requires]`;
boot then puts its `src` on your path. Import it lazily and handle its absence, as the CLI does:

```python
from xfc_core.errors import XfcError


def manager(root):
    try:
        from xfc_manager.manager import Manager
    except ImportError:
        raise XfcError("the module manager (xfc.manager) is not installed") from None
    return Manager(root)
```

The public API (xfc-manager 1.0; also importable as `xfc_manager.Manager` and so on):

| Call | Result |
|---|---|
| `Manager(root)` | Reads the sources and the manager's settings; no network yet |
| `m.check_updates(ids=None)` | `list[Update]` (`id`, `current`, `target`, `source`, `changelog_url`, `live_ok`, `reason`); cheap and safe from a background thread |
| `m.plan_install(specs)`, `m.plan_update(ids=None)` | A `Plan` (`changes`, `held_back`, `runtime`; false when empty) to show before acting. Specs are `conv.pillow`, `conv.pillow@1.0.0` or `conv.pillow>=1.0` |
| `describe_plan(plan)` | Lines describing the plan, for a prompt |
| `m.stage(plan, progress=None)` | `StageResult` (`staged`, `failed`, `warnings`). Downloads, verifies, builds and checks new versions beside the active ones. `progress(module_id, stage, fraction)` |
| `m.activate(ids=None, live_ok=False)` | `ActivateResult` (`activated`, `deferred`). With other instances running, only converters, formats and libraries are activated, and only with `live_ok=True` |
| `m.install(specs, progress=None)`, `m.update(ids=None, progress=None)` | Plan, stage and activate (`live_ok=True`) in one call |
| `m.uninstall(ids, purge=False, force=False)`, `m.rollback(id)`, `m.pin(id, version=None)`, `m.unpin(id)`, `m.set_channel(id, channel)` | Module management |
| `m.search(text)`, `m.info(id)`, `m.state()`, `m.catalog()` | Registry and installed state |
| `m.link(path)`, `m.unlink(id)`, `m.verify()`, `m.repair()`, `m.gc()` | Maintenance |
| `xfc_manager.restart(argv=None, resume_state=None)` | Ends the process with code 75 so the launcher activates staged versions and starts the entry point again with `argv`; let the `SystemExit` propagate |
| `xfc_manager.resume_state()` | In the restarted process: the `resume_state` passed to `restart()`, or `None` |

The entry point decides the update policy: when to check, what to stage, and whether new
versions take effect now (`activate(..., live_ok=True)` for converters and formats),
after a restart (`restart()`), or at the next start (do nothing; the launcher activates staged
versions). The CLI's policy is described in
[architecture §10](../architecture.md#10-update-flow-decided-by-the-entry-point-launchers).
Manager errors derive from `xfc_manager.errors.ManagerError`, itself an `XfcError`.
