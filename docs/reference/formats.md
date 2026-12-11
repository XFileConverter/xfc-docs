# Formats

File formats need no module of their own: any module declares the MIME types it uses in
`[[tool.xfc.formats]]`, and core merges the declarations (see the
[manifest reference](../conventions.md#toolxfcformats)). A **format module** is for something
else: it defines one **internal format**, an in-memory representation that converters pass to
each other, such as `xfc/raster` for decoded images. With internal formats, N decoders and M
encoders cover N × M conversions.

| | Example |
|---|---|
| Internal format id | `xfc/raster` |
| Module id | `fmt.raster` |
| Repository | `xfc-format-raster` |
| Python package | `xfc_format_raster` |

## Manifest

```toml
[project]
name = "xfc-format-raster"
version = "0.1.0"
description = "Internal raster image format (xfc/raster): pixel buffers plus image metadata"
requires-python = ">=3.13"
dependencies = []

[tool.xfc]
schema = 1
id = "fmt.raster"
kind = "format"
platforms = ["linux", "macos", "windows"]

[tool.xfc.requires]
"xfc.core" = ">=0.1,<1"

[[tool.xfc.formats]]
id = "xfc/raster"
internal = true
version = 1
label = "Raster image (internal)"
category = "image"
api = "xfc_format_raster:Raster"
features = ["alpha", "animation", "icc", "exif", "xmp", "high-bit-depth"]
```

Rules (checked by the validator and the catalog):

- A format module must define the internal format named after it: `fmt.raster` → `xfc/raster`.
  Only format modules may define internal formats; the catalog ignores (with a warning) an
  internal format declared by another kind, or a second definition of the same id.
- `internal = true` needs an integer `version` ≥ 1, and forbids `extensions`, `magic`,
  `aliases` and `parent`: internal formats are never detected from files and never the source
  or target of a user's request. They only appear between two steps of a route.
- `api` names the class that carries the format between processes (`"package.module:Class"`,
  inside this module's package). Without it the validator warns, and the format can only be
  used within one converter module.
- Format modules declare no conversions.

## The API class

The format's Python API is whatever its users need: `xfc_format_raster` has a `Raster` dataclass
(width, height, mode, bit depth, frames, ICC profile, EXIF, XMP, DPI, loop count, `extra`) with
validation and helpers. Core only needs two methods on the class named by `api`:

```python
class Raster:
    def __xfc_dump__(self) -> tuple[dict, dict[str, bytes | memoryview]]:
        """(meta, buffers): JSON-serialisable metadata and named binary buffers."""

    @classmethod
    def __xfc_load__(cls, meta: dict, buffers: dict[str, memoryview]) -> "Raster":
        """Rebuild an object from what __xfc_dump__ returned."""
```

- `meta` must survive `json.dumps()`. Put the bulk data in `buffers` (any bytes-like object);
  it is never encoded as JSON.
- `__xfc_load__` receives every buffer as a read-only `memoryview` (possibly over a memory-mapped
  file). Keep it as is to avoid copies, or copy with `bytes()`.
- Put the format version into `meta` and check it in `__xfc_load__`, as `Raster` does. Core
  0.4 stores the manifest's `version` but does not compare it.
- `dump → load → dump` must give the same `meta` and buffers; the
  [format conformance tests](testing.md#format-modules) check exactly this.

A minimal format module (verified with `format_conformance_tests`):

```python
"""Internal text format ``xfc/text`` (version 1). Standard library only."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Any

FORMAT = "xfc/text"
VERSION = 1


@dataclass
class Text:
    content: str
    language: str | None = None  # BCP 47 tag, if known

    def __xfc_dump__(self) -> tuple[dict[str, Any], dict[str, bytes]]:
        meta = {"version": VERSION, "language": self.language}
        return meta, {"content": self.content.encode("utf-8")}

    @classmethod
    def __xfc_load__(cls, meta: dict[str, Any], buffers: dict[str, memoryview]) -> Text:
        if meta.get("version") != VERSION:
            raise ValueError(f"xfc/text version {meta.get('version')} is not supported")
        return cls(bytes(buffers["content"]).decode("utf-8"), meta.get("language"))
```

with `api = "xfc_format_text:Text"` in its manifest.

### Standard library only

A format module's `src` is put on the import path of every module that requires it; its own
environment is never used. Keep the API standard-library only. Optional integrations import
inside the function, so they work only where the *calling* module has the package:

```python
def to_numpy(self, frame: int = 0):
    import numpy as np  # optional dependency of the caller
    ...
```

## How converters use it

A converter that reads or writes `xfc/raster` requires the format module, imports its class and
returns or receives objects (see [Converters](converters.md#files-and-internal-objects)):

```toml
[tool.xfc.requires]
"xfc.core" = ">=0.4,<1"
"fmt.raster" = ">=0.1,<1"

[dependency-groups]
dev = ["pytest>=8", "xfc-core", "xfc-format-raster"]

[tool.uv.sources]
xfc-core = { git = "https://github.com/XFileConverter/xfc-core", branch = "main" }
xfc-format-raster = { git = "https://github.com/XFileConverter/xfc-format-raster", branch = "main" }
```

The dev dependency is only for tests and your editor; at runtime the manager provides the
installed version of `fmt.raster`, and boot puts its `src` on the worker's path.

## Moving objects between processes

The planner groups consecutive steps served by the same module into one *run*. Where an
internal object goes depends on where the next step runs:

```mermaid
flowchart LR
    A["photo.heic"] -->|"another module<br/>decodes"| R1(("xfc/raster"))
    R1 -->|"transport:<br/>__xfc_dump__ / __xfc_load__"| R2(("xfc/raster"))
    R2 -->|"conv.pillow<br/>encodes"| B["photo.webp"]
    C["photo.png"] -->|"conv.pillow decode"| R3(("xfc/raster")) -->|"same worker,<br/>object passed as is"| D["photo.webp"]
```

- **Same module (fused):** the worker passes the object returned by one step directly as
  `job.input` of the next. Nothing is serialised.
- **Different modules:** the producing worker calls `__xfc_dump__()` and hands the result to a
  *transport*; the consuming worker loads the class named by the format's `api` and calls
  `__xfc_load__()`. Only a small JSON descriptor goes over the control channel.

Core 0.4 has one transport, `file`: each buffer is written to a file in the job directory and
read back through a read-only memory map. The descriptor looks like this:

```json
{"transport": "file", "format": "xfc/raster", "meta": {"version": 1, "width": 640, "…": "…"},
 "buffers": [{"name": "frame-0", "path": "…/run0/object/000-frame-0.bin", "size": 1228800}]}
```

Shared memory and pipes are planned as further transports
([architecture §7b](../architecture.md#7b-internal-formats-intermediate-representations)); they
need no change to format or converter code.

## Versioning

The module is versioned like any other (below 1.0.0 for now). A change that breaks
what converters use (fields, meaning of buffers, `meta` layout) needs a MAJOR bump, and
converters pin a range such as `"fmt.raster" = ">=0.1,<1"`. Only one version of a format module
is active in a root, so the ranges of all converters that require it must overlap; the manager's
resolver holds back an update that would break one of them.

## Tests

```python
from xfc_core.testing import format_conformance_tests

from xfc_format_raster import Frame, Raster


def samples() -> list[Raster]:
    return [
        Raster.single(2, 1, "RGB", bytes([255, 0, 0, 0, 255, 0])),
        Raster(1, 2, "RGBA", [Frame(bytes(8), 100), Frame(bytes(range(8)), 50)], loop=0),
    ]


globals().update(format_conformance_tests(samples))
```

See [Testing](testing.md#format-modules). Converter modules that use the format exercise it
through real workers in their own conformance tests.
