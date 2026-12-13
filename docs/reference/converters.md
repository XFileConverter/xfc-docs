# Converters

A converter module turns files of one format into another, or into and out of an
[internal format](formats.md). It consists of declarations in `pyproject.toml` (formats,
conversions, options) and one Python class. Core plans routes from the declarations alone and
imports the class only inside a worker process.

## How a converter runs

1. An entry point asks the [engine](entrypoints.md#the-engine) to convert a file. The engine
   detects the input format and plans the cheapest route through the declared conversions.
2. For every module on the route, the engine starts one **worker process** (or reuses the one it
   already has): `python -I -c "<boot shim>" <core src> worker conv.<name>@<version>`, with the
   module's import paths set up and the root as working directory.
3. The worker imports the class named in `[tool.xfc.converter] entry` on first use and creates
   it once: `MyConverter(ctx)`. The same instance serves every later request of that engine
   session, so keep per-file state out of `self`.
4. Before the module is used for the first time in a session, the engine calls `probe()`.
5. For each step of the route, the worker builds a `Job` and calls `convert(job, progress)`.
   Consecutive steps served by the same module (a *run*, such as `png → xfc/raster → webp` in
   `conv.pillow`) go to one worker request, and the object between them is passed in memory.

```mermaid
sequenceDiagram
    participant E as Engine (entry process)
    participant W as Worker (conv.pillow)
    E->>W: probe
    W-->>E: availability
    E->>W: run (steps, input path, output path)
    loop each step
        W->>W: convert(job, progress)
        W-->>E: progress
    end
    W-->>E: result (outputs, warnings)
    E->>E: validate outputs, move into place
```

## Manifest

The parts a converter needs (every key is in the
[manifest reference](../conventions.md#manifest-reference-pyprojecttoml-schema-1)):

```toml
[tool.xfc]
schema = 1
id = "conv.example"
kind = "converter"
platforms = ["linux", "macos", "windows"]

[tool.xfc.requires]
"xfc.core" = ">=1.0,<2"

[tool.xfc.converter]
entry = "xfc_conv_example.plugin:ExampleConverter"   # must be inside this module's package

[[tool.xfc.formats]]                                 # every format the conversions mention
id = "text/csv"
extensions = ["csv"]
label = "CSV table"

[[tool.xfc.conversions]]
from = ["text/csv"]
to = ["application/json"]
cost = 1
[tool.xfc.conversions.options]
indent = { type = "int", default = 2, min = 0, max = 8, label = "Indent" }
```

- Each `from × to` pair of a `[[tool.xfc.conversions]]` entry is one edge of the conversion
  graph. The planner minimises the summed `cost` of a route, then prefers fewer module switches,
  then fewer hops.
- A conversion whose `from` equals its `to` (`image/png → image/png`) is only used when the user
  asks for the format the file already has (a re-encode).
- Declare the formats you use with extensions and, where possible, `magic` signatures: detection
  and output validation depend on them. Declarations of all installed modules are merged, so it
  doesn't matter that another module declares the same format.
- `streaming`, `preserves` and `features` are validated and stored, but core 1.0 does not act on
  them yet (there is no streaming transport and no loss warning).

## The `Converter` class

```python
from xfc_core.converter import Availability, Converter, Job, Progress, Result


class ExampleConverter(Converter):
    def probe(self) -> Availability:          # optional
        return Availability()

    def convert(self, job: Job, progress: Progress) -> Result:
        ...
        return Result()
```

| Member | Meaning |
|---|---|
| `__init__(self, ctx)` | Stores the [`ModuleContext`](api.md#xfc_core.context.ModuleContext) as `self.ctx`. If you override it, call `super().__init__(ctx)` and keep it cheap. |
| `probe() -> Availability` | Checks that everything the converter needs is present. The default says "available". |
| `convert(job, progress) -> Result` | Converts one step. Abstract: every converter implements it. |

There are no other hooks. Settings migration is a module-level function, see
[Module settings](config.md#migrating-settings).

### `self.ctx`

| Attribute | Meaning |
|---|---|
| `ctx.module_id`, `ctx.version` | This module's id and version |
| `ctx.manifest` | The parsed manifest ([`Manifest`](api.md#xfc_core.manifest.Manifest)); e.g. `ctx.manifest.conversions[job.conversion]` |
| `ctx.config` | This module's settings, validated, defaults filled in, read-only (see [Module settings](config.md)) |
| `ctx.secret(key)` | A `secret = true` setting with its reference (`secret:NAME`, `env:NAME`…) resolved ([Secret values](config.md#secret-values)) |
| `ctx.data_dir` | `<root>/data/<module id>/`: persistent data that survives updates; created on first use |
| `ctx.cache_dir` | `<root>/cache/<module id>/`: disposable data; created on first use |
| `ctx.log` | A `logging.Logger` named `xfc.<module id>` |
| `ctx.root` | The [`Root`](api.md#xfc_core.root.Root) |

## `Job`

One step of a conversion, as the converter sees it. A frozen dataclass:

| Field | Type | Meaning |
|---|---|---|
| `id` | `str` | Request id plus step index, for logs |
| `source` | `str` | Format id of this step's input (canonical, never an alias) |
| `target` | `str` | Format id this step must produce |
| `input` | `Path` or object | An absolute path, or an internal-format object when `source` is internal |
| `output` | `Path \| None` | The file to write; `None` when `target` is internal (return an object instead) |
| `output_dir` | `Path` | Where extra files go when the step produces several |
| `workdir` | `Path` | Scratch directory; deleted with the job |
| `options` | `Mapping[str, Any]` | This step's options, validated, with every default filled in |
| `conversion` | `int` | Index of the `[[tool.xfc.conversions]]` entry this step uses |
| `input_path` | `Path` (property) | `input` as a path; raises `TypeError` if it is an object |

Things to rely on:

- `job.output` lies in the job directory (`<root>/cache/jobs/<job>/…`) and has the first
  extension of the target format (`out` if it has none). Its directory exists. Write exactly
  this file; the engine moves it to the user's destination afterwards, so a failed or cancelled
  job never leaves a half-written file there.
- `job.input` is never modified by you: it may be the user's own file.
- `workdir` and `output_dir` are created before the first step. They are shared by the steps of
  one run and deleted, with the whole job directory, when the conversion ends.
- `source` and `target` are always one of the pairs your conversion entry declares. A
  conversion entry with several `from` and `to` ids receives every combination, so branch on
  `job.source` and `job.target` (or on `job.conversion`).

## `Result`

```python
Result(outputs=[], object=None, warnings=[])
```

| Field | Meaning |
|---|---|
| `outputs` | Files written. Leave it empty when you wrote exactly `job.output`. |
| `object` | The internal-format object, when `job.target` is internal (`job.output is None`) |
| `warnings` | Short messages for the user: what the conversion lost or changed |

The worker checks the result: `convert()` must return a `Result`; for an internal target
`object` must be set; every path in `outputs` must exist; only the last step of a route may
produce several files. The engine then checks the final files: they must exist, be non-empty
and, when the target format (or a format that has it as `parent`) declares `magic`, match one of
the signatures. Otherwise the conversion fails with `OutputError`.

**Several output files** (pages of a document, frames of a video): write them into
`job.output_dir` (or use `job.output` for the first) and return them in order,
`Result(outputs=[p1, p2, …])`. The engine places them as `<stem>-1.<ext>`, `<stem>-2.<ext>`, …

**Warnings** from every step are collected into the engine's `ConversionReport.warnings`; the
CLI prints each as `xfc-cli: <file>: warning: <text>`. Report each loss once:

```python
return Result(warnings=["JPEG has no transparency: alpha channel dropped"])
```

## Progress and cancellation

`progress` reports to the host and carries the cancel request:

| Member | Meaning |
|---|---|
| `progress.update(fraction=None, message=None)` | `fraction` of **this step** (clamped to 0…1; `None` = unknown) and an optional short message. Cheap to call often: messages are throttled to one per 0.1 s; the first one and `fraction=1.0` are always sent. |
| `progress.check()` | Raises `xfc_core.errors.Cancelled` once the host asked to cancel. Call it in every long loop. |
| `progress.cancelled` | `True` once cancelled, without raising. |

The engine turns step progress into overall progress
(`ProgressEvent.overall = (step + fraction) / steps`).

When the user cancels, the host sends `cancel` and waits **5 seconds**; a worker that is still
busy is then killed and replaced for the next job. The worker also checks for cancellation
before each step. So:

- call `progress.check()` regularly in loops (`conv.pillow` calls it once per frame);
- don't catch `Cancelled` (or a bare `Exception` around code that calls `check()`) without
  re-raising it;
- when you wait for an external program, poll `progress.cancelled` and stop the program
  yourself:

```python
proc = subprocess.Popen(cmd, cwd=job.workdir)
while proc.poll() is None:
    if progress.cancelled:
        proc.terminate()
        proc.wait()
        progress.check()        # raises Cancelled
    time.sleep(0.1)
```

## Options

Per-job options are declared inline on the conversion entry, with the same field spec as
settings (types `str`, `path`, `int`, `float`, `bool`, `enum`; see
[`[tool.xfc.config]`](../conventions.md#toolxfcconfig)). Field names are `snake_case`.

```toml
[tool.xfc.conversions.options]
quality = { type = "int", default = 90, min = 1, max = 100, label = "Quality", help = "JPEG and lossy WebP" }
lossless = { type = "bool", default = false, label = "Lossless", help = "WebP only" }
```

How options reach the converter:

1. The user passes text, e.g. `xfc-cli convert in.png -t webp -O quality=80`. An entry point passes
   these as `options={"quality": "80"}` to `Engine.convert()`.
2. The engine gives `key=value` to **every step of the route whose option schema has `key`**;
   `conv.pillow.quality=80` limits it to that module's steps. A key no step accepts is an
   `OptionError`. Each value is parsed by the field's type (`int("80")`, `yes`/`no` for bool, …)
   and checked against `min`, `max` and `choices`.
3. The worker validates the options of each step again and fills in every default, so
   `job.options["quality"]` always exists; you don't need `.get()` with a fallback.

`xfc-cli routes png webp` shows a route with the options of each step; an entry point gets the same
from `route.steps[i].options.describe()`.

Options describe *how* to convert. A choice that changes *what* comes out (another format, a
different number of files) is better modelled as a separate format or conversion.

## Files and internal objects

A step reads and writes either files or objects:

| `job.source` | `job.target` | You get | You return |
|---|---|---|---|
| file format | file format | `job.input_path` | write `job.output`, `Result()` |
| file format | internal (`xfc/…`) | `job.input_path` | `Result(object=obj)` (*decoder*) |
| internal | file format | `job.input` is the object | write `job.output`, `Result()` (*encoder*) |

A converter that only decodes into an internal format, or only encodes from one, is enough to
join the graph: the planner chains it with other modules' decoders and encoders
(`heic → xfc/raster → webp`). Internal formats are never the source or target of a user's
request and are never detected from files.

To use an internal format:

1. Require its module: `[tool.xfc.requires] "fmt.raster" = ">=1.0,<2"` (the validator insists).
   At runtime its code is on your path; for development add it as a dev dependency from git,
   like `xfc-core`.
2. Import its API class and build or read objects of it:

```python
from xfc_format_raster import Frame, Raster

def convert(self, job: Job, progress: Progress) -> Result:
    if job.target == "xfc/raster":                       # decode
        return Result(object=Raster.single(w, h, "RGB", pixels))
    raster: Raster = job.input                           # encode
    ...
```

You never serialise anything yourself. Within one run the object is passed as is. When the next
step runs in another module, core serialises it with the format's `__xfc_dump__()` and the other
worker rebuilds it with `__xfc_load__()`; see [Formats](formats.md#moving-objects-between-processes).
An object that crossed processes holds read-only `memoryview`s over memory-mapped files, so treat
buffers as read-only (copy with `bytes()` when you need to).

## Errors

To fail a step, raise any exception with a clear message. The worker reports its type, message
and traceback; the engine raises
[`ConversionError`](api.md#xfc_core.errors.ConversionError), shown to the user as
`conv.example: ValueError: the CSV file has no data rows`. The worker survives and serves the next
job. There is no special exception class for converters: use built-in ones (`ValueError` for
bad input, `OSError` for I/O, `RuntimeError` for a failing tool).

If the worker process dies (a crash in native code, `os._exit`), the engine raises
`WorkerCrashed` with the exit code and the last 50 lines of the worker's stderr, and starts a
new worker for the next job.

## Files, logging and output streams

- Put temporary files in `job.workdir`, never next to the input or in the system temp directory.
  Put files that should outlive the job in `ctx.cache_dir` (disposable) or `ctx.data_dir`
  (kept across updates). Never write outside the root.
- The worker's working directory is the root; use absolute paths (all paths in `Job` are).
- Log with `self.ctx.log`. A worker logs to its stderr (level from `XFC_LOG_LEVEL`, default
  `INFO`); the host forwards each line to its own log as `xfc.worker.<module id>`.
- `print()` is harmless: the worker points `sys.stdout` and file descriptor 1 at stderr before
  loading your code, so neither Python nor native libraries can corrupt the protocol.

## Dependencies, platforms and availability

- **Python packages** go in `[project.dependencies]`. The manager installs them into the module's
  own environment, locked by the `pylock.toml` the release builds from `uv.lock`. Never list XFC
  modules there (that is what `[tool.xfc.requires]` is for); `xfc-core` and the formats you use
  are dev dependencies only.
- **Imports:** the class is imported only inside a worker, so importing heavy packages at the top
  of the plugin module is fine. If the import fails, the probe reports the module as unavailable
  with the error.
- **Platforms:** `platforms` lists where the module works; the manager only installs it there.
- **External programs and optional features** are checked in `probe()`, which runs in the worker
  with your environment:

```python
import shutil

def probe(self) -> Availability:
    if shutil.which("ffmpeg") is None:
        return Availability.unavailable("ffmpeg not found on the PATH")
    return Availability()
```

  If only some conversions are impossible here, keep the module available and list the
  `(from, to)` pairs it can't do; `conv.pillow` does this when Pillow was built without WebP:

```python
return Availability(disabled=(("xfc/raster", "image/webp"), ("image/webp", "xfc/raster")))
```

How the engine uses the probe: it probes each module of a planned route once per session. A
module that is unavailable (or whose probe raises) is left out and the route is planned again; a
route that uses a disabled pair is planned again around it. If no route remains, the engine raises
[`UnavailableError`](api.md#xfc_core.errors.UnavailableError) naming the module and the reason.
A probe should be quick (it has 60 seconds) and must not convert anything.

## Complete example

A stdlib-only converter from CSV to JSON with two options, verified against xfc-core 1.0.0.
Generate the skeleton with `./xfc-dev/xfcdev.py new-module converter csvjson -d "CSV tables to
JSON arrays of objects"` and fill it in:

=== "pyproject.toml (excerpt)"

    ```toml
    [project]
    name = "xfc-conv-csvjson"
    version = "0.1.0"
    description = "CSV tables to JSON arrays of objects"
    requires-python = ">=3.13"
    dependencies = []                  # stdlib only: no environment is built

    [dependency-groups]
    dev = ["pytest>=8", "xfc-core"]    # core is provided by the manager at runtime

    [tool.uv.sources]
    xfc-core = { git = "https://github.com/XFileConverter/xfc-core", branch = "main" }

    [tool.xfc]
    schema = 1
    id = "conv.csvjson"
    kind = "converter"
    platforms = ["linux", "macos", "windows"]

    [tool.xfc.requires]
    "xfc.core" = ">=1.0,<2"

    [tool.xfc.converter]
    entry = "xfc_conv_csvjson.plugin:CsvJsonConverter"

    [[tool.xfc.formats]]
    id = "text/csv"
    label = "CSV table"
    category = "table"
    extensions = ["csv"]

    [[tool.xfc.formats]]
    id = "application/json"
    label = "JSON document"
    category = "data"
    extensions = ["json"]

    [[tool.xfc.conversions]]
    from = ["text/csv"]
    to = ["application/json"]
    cost = 1
    [tool.xfc.conversions.options]
    delimiter = { type = "enum", choices = ["comma", "semicolon", "tab"], default = "comma", label = "Delimiter" }
    indent = { type = "int", default = 2, min = 0, max = 8, label = "Indent", help = "0 = one line" }
    ```

=== "src/xfc_conv_csvjson/plugin.py"

    ```python
    """Converter class, named in [tool.xfc.converter] entry. Imported only inside a worker."""

    from __future__ import annotations

    import csv
    import json

    from xfc_core.converter import Converter, Job, Progress, Result

    DELIMITERS = {"comma": ",", "semicolon": ";", "tab": "\t"}


    class CsvJsonConverter(Converter):
        def convert(self, job: Job, progress: Progress) -> Result:
            delimiter = DELIMITERS[job.options["delimiter"]]  # validated, defaults filled in
            rows: list[dict[str, str]] = []
            warnings: list[str] = []
            with job.input_path.open(newline="", encoding="utf-8-sig") as f:
                reader = csv.DictReader(f, delimiter=delimiter)
                for n, row in enumerate(reader, 1):
                    extra = row.pop(None, None)  # cells beyond the header
                    if extra:
                        warnings.append(f"row {n}: {len(extra)} cell(s) without a header dropped")
                    rows.append(row)
                    if n % 1000 == 0:
                        progress.check()  # raises Cancelled once the host cancels
                        progress.update(None, f"{n} rows read")  # fraction unknown
            if not rows:
                raise ValueError("the CSV file has no data rows")
            assert job.output is not None  # the target is a file format
            indent = job.options["indent"] or None
            with job.output.open("w", encoding="utf-8") as f:
                json.dump(rows, f, indent=indent, ensure_ascii=False)
            progress.update(1.0)
            return Result(warnings=warnings[:10])  # outputs default to [job.output]
    ```

=== "tests/test_plugin.py"

    ```python
    import json
    from pathlib import Path

    import pytest
    from xfc_core.context import ModuleContext
    from xfc_core.converter import Job, Progress
    from xfc_core.manifest import load_manifest
    from xfc_core.root import Root

    from xfc_conv_csvjson.plugin import CsvJsonConverter

    MODULE_DIR = Path(__file__).resolve().parent.parent


    @pytest.fixture
    def converter(tmp_path: Path) -> CsvJsonConverter:
        ctx = ModuleContext(Root(tmp_path / "root"), load_manifest(MODULE_DIR))
        return CsvJsonConverter(ctx)


    def job(tmp_path: Path, text: str, **options: object) -> Job:
        src = tmp_path / "in.csv"
        src.write_text(text, encoding="utf-8")
        return Job(
            id="test",
            source="text/csv",
            target="application/json",
            input=src,
            output=tmp_path / "out.json",
            output_dir=tmp_path / "extra",
            workdir=tmp_path / "work",
            options={"delimiter": "comma", "indent": 2, **options},
        )


    def test_convert(converter: CsvJsonConverter, tmp_path: Path) -> None:
        j = job(tmp_path, "a;b\n1;2\n", delimiter="semicolon")
        result = converter.convert(j, Progress())
        assert json.loads(j.output.read_text()) == [{"a": "1", "b": "2"}]
        assert result.warnings == []


    def test_extra_cells_warn(converter: CsvJsonConverter, tmp_path: Path) -> None:
        result = converter.convert(job(tmp_path, "a\n1,2\n"), Progress())
        assert "without a header" in result.warnings[0]
    ```

=== "tests/test_conformance.py"

    ```python
    from xfc_core.testing import conformance_tests

    globals().update(conformance_tests())
    ```

    Plus a sample, `tests/samples/people.csv`:

    ```text
    name,city
    Ada,London
    Linus,Helsinki
    ```

`uv run pytest` then runs five tests: the two unit tests, and the conformance suite's manifest
check, probe, and `people.csv: text/csv > application/json` through a real worker. With the module
linked into the dev root (`./xfc-dev/xfcdev.py dev-root`):

```sh
./xfc-dev/xfcdev.py run -- convert people.csv -t json -O indent=0
./xfc-dev/xfcdev.py run -- routes csv json
```

For a converter with Python dependencies and an internal format, read
[xfc-conv-pillow](https://github.com/XFileConverter/xfc-conv-pillow)
(`src/xfc_conv_pillow/plugin.py`): a decoder and an encoder for `xfc/raster`, a probe with
`disabled` pairs, options and loss warnings.
