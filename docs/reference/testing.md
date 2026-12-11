# Testing

Modules are tested with pytest. Core ships a **conformance suite** (`xfc_core.testing`) that
starts a converter in real worker processes and runs its declared conversions on sample files;
format modules get a smaller one for their transport. Unit tests of your own code sit next to
it. The same tests run locally and in CI, and a release only happens when they pass.

A converter repository typically has:

```
tests/
├─ test_module.py        from the template: id and kind, the package imports
├─ test_conformance.py   the conformance suite
├─ test_plugin.py        your unit tests
└─ samples/              small input files, one or more per source format
```

## Running the tests

```sh
uv sync                                         # dev environment: pytest, xfc-core, required formats
uv run pytest
uv run python -m xfc_core.manifest validate .   # the manifest check CI runs
uvx ruff check . && uvx ruff format .
```

`xfc-core` (and every format or library module you require) is a dev dependency taken from git;
see [Formats](formats.md#how-converters-use-it).

## Converter modules: `conformance_tests()`

```python
# tests/test_conformance.py
from xfc_core.testing import conformance_tests

globals().update(conformance_tests())
```

```python
conformance_tests(samples="tests/samples", module_dir=None, modules=None, objects=None) -> dict[str, Any]
```

| Parameter | Meaning |
|---|---|
| `samples` | Directory of sample files, relative to the module directory (or absolute) |
| `module_dir` | The module checkout; default: the nearest directory, from the working directory upwards, whose `pyproject.toml` contains `[tool.xfc]` |
| `modules` | `{module id: path}` of required format or library checkouts, to override the search below |
| `objects` | `{internal format id: factory}`: input objects for conversions *out of* that format (encoders); see below (core 0.5) |

It returns a fixture and three tests, which `globals().update()` hands to pytest:

| Name | What it does |
|---|---|
| `xfc_engine` | Fixture (per test module): a temporary root in which this checkout and its requirements are linked, and an `Engine` on it |
| `test_xfc_manifest` | The manifest validates without errors (warnings are allowed) |
| `test_xfc_probe` | The module starts in a real worker and `probe()` runs; if the probe says the module is unavailable here, the test is skipped with the reason |
| `test_xfc_conversion[…]` | One case per conversion with a sample, run through the worker |

**How cases are built.** Every regular file in `samples/` (except hidden ones) is detected
with the catalog of this module and its requirements, by magic bytes and then extension; files
that can't be detected are ignored. Then for every declared `from × to` pair whose `from` is a
file format with at least one sample:

- if `to` is a file format, the case is that one step;
- if `to` is internal (a decoder), the case is chained with each of this module's own
  conversions out of that internal format into a file format (decode → encode); a module that
  only decodes gets a one-step case that checks the object it returns;
- a conversion whose `from` is internal (an encoder) gets one case when `objects` has a factory
  for that format. The factory is called inside the test, with the required format modules'
  `src` on the path, and each object it returns is passed in through the file transport:

    ```python
    def rasters():
        from xfc_format_raster import Raster

        return [Raster.single(4, 2, "RGB", bytes(24)), Raster.single(1, 1, "L", b"\x80")]

    globals().update(conformance_tests(objects={"xfc/raster": rasters}))
    ```

Case ids look like `photo.jpg: image/jpeg > xfc/raster > image/png`.

**What a case checks.** The steps run in the worker with default options (as one fused request,
like the engine does for steps of one module). The final files must exist, be non-empty and
match a signature of the target format if it declares `magic`. Cases that use a pair the
probe lists in `disabled` are skipped.

**Required format and library modules** must be checkouts. For each one (transitively), the
suite looks in this order for a directory named after its repository (`xfc-format-raster`):

1. the path given in `modules={"fmt.raster": "…"}`;
2. each directory in `XFC_MODULE_DIRS` (`os.pathsep`-separated); CI clones them there;
3. next to this checkout (`../xfc-format-raster`), the [workspace](../development.md#workspace)
   layout.

If one is missing, the worker tests are skipped with a message that names it; the manifest test
still runs.

**Environment.** The temporary root has no runtime of its own, so workers run on the base
interpreter of the Python running pytest, with the module's `.venv` (the one `uv sync`
created) as package container. Run the suite through `uv run pytest` after `uv sync`.

## Unit tests for a converter

Call the converter directly: create it with a context, build a `Job`, pass a `Progress()`.

```python
from xfc_core.context import ModuleContext
from xfc_core.converter import Job, Progress
from xfc_core.manifest import load_manifest
from xfc_core.root import Root

ctx = ModuleContext(Root(tmp_path / "root"), load_manifest(MODULE_DIR))
converter = CsvJsonConverter(ctx)
options = ctx.manifest.conversions[0].options.validate({"indent": 0})   # defaults filled in
job = Job(
    id="test", source="text/csv", target="application/json",
    input=src, output=tmp_path / "out.json",
    output_dir=tmp_path / "extra", workdir=tmp_path / "work", options=options,
)
result = converter.convert(job, Progress())
```

- `Root(path)` needs no existing directory until something is written (`ctx.data_dir`,
  `ctx.cache_dir` and saved settings create their directories). `ctx.config` reads
  `<root>/config/<id>.toml` if you put one there.
- Outside a worker nothing creates `workdir` and `output_dir`; create them in the test if your
  code expects them.
- `options` must hold every option, as in a worker: use
  `ctx.manifest.conversions[i].options.validate({...})`, which fills in defaults and checks
  values.
- `Progress(emit)` records progress: `Progress(lambda fraction, message: events.append(...))`.
- Cancellation: `Progress(cancel=event)` with a set `threading.Event` makes `progress.check()`
  raise `xfc_core.errors.Cancelled`.
- Testing a decoder or encoder separately: call the functions behind `convert()` directly,
  as `xfc-conv-pillow`'s `tests/test_plugin.py` does with `decode()` and `encode()`.

A full example is on the [Converters](converters.md#complete-example) page.

## Format modules: `format_conformance_tests()` { #format-modules }

```python
from xfc_core.testing import format_conformance_tests

from xfc_format_raster import Raster

globals().update(format_conformance_tests(lambda: [Raster.single(1, 1, "RGB", b"\0\0\0")]))
```

```python
format_conformance_tests(factory, module_dir=None) -> dict[str, Any]
```

`factory()` returns objects of the API class that cover its features (empty values, optional
fields, several buffers). The generated tests:

| Test | Checks |
|---|---|
| `test_xfc_manifest` | The manifest validates without errors |
| `test_xfc_api_declared` | The module defines at least one internal format, and each has `api` |
| `test_xfc_transport_roundtrip[file]` | For every object and every transport: the descriptor is JSON, `__xfc_load__` gives an object of the same class, and dumping it again gives the same `meta` and buffer bytes |

## CI

Every module repository has three thin workflows that call the organisation's reusable
[`test-module.yml`](https://github.com/XFileConverter/.github/blob/main/.github/workflows/test-module.yml)
and `release-module.yml` at the tag `v1`:

| Workflow | Runs on | Purpose |
|---|---|---|
| `ci.yml` | pushes to `main`, pull requests | Tests on Linux and Windows |
| `ci-macos.yml` | pushes, pull requests, `v*` tags | Tests on macOS, **advisory** |
| `release.yml` | `v*` tags | Tests on Linux and Windows, then the release |

`test-module.yml` has two jobs:

1. **Manifest & lint** (Linux, Python 3.13): `ruff check` and `ruff format --check`; the manifest
   validator of the xfc-core release pinned in the `.github` repository's `ci/core-ref`
   (input `core-ref` overrides it); `uv lock --check`, so a stale `uv.lock` fails.
2. **Test** (every OS in `os` × Python 3.13 and 3.14): clones every `fmt.*` and `lib.*` module
   the manifest requires, transitively, from the default branch into one directory and sets
   `XFC_MODULE_DIRS` to it; then `uv sync --locked` and `uv run pytest`.

On runners listed in `advisory-os` (default `["macos-latest"]`) a failure is only a warning
annotation. macOS runners are scarce and often time out, so macOS runs in its own workflow and
never holds CI or a release up; see [Conventions](../conventions.md#repository-layout).

Inputs of `test-module.yml`: `python-versions`, `os`, `advisory-os` (JSON lists), `ci-ref` (ref
of the `.github` repository for the CI scripts, default `v1`) and `core-ref`.
