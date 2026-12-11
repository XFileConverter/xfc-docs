# Libraries

A library module (`lib.<name>`, repository `xfc-lib-<name>`, package `xfc_lib_<name>`) holds
Python code that several modules share, such as helpers for one family of formats or a wrapper
around an external tool. It declares no conversions, no entry point and no internal format. No
library module exists yet; the mechanism is the one format modules use.

## Manifest

```toml
[project]
name = "xfc-lib-example"
version = "0.1.0"
description = "Shared helpers for …"
requires-python = ">=3.13"
dependencies = []

[tool.xfc]
schema = 1
id = "lib.example"
kind = "library"
platforms = ["linux", "macos", "windows"]

[tool.xfc.requires]
"xfc.core" = ">=0.4,<1"
```

A library may also declare ordinary file formats (`[[tool.xfc.formats]]`) and its own
[settings](config.md).

## Using a library

A module that needs the library requires it and imports its package:

```toml
[tool.xfc.requires]
"xfc.core" = ">=0.4,<1"
"lib.example" = ">=0.1,<1"

[dependency-groups]
dev = ["pytest>=8", "xfc-core", "xfc-lib-example"]   # for tests and the editor only

[tool.uv.sources]
xfc-lib-example = { git = "https://github.com/XFileConverter/xfc-lib-example", branch = "main" }
```

```python
from xfc_lib_example import helper
```

At runtime boot puts the library's `src` on the import path of every process of a module that
requires it, directly or through another format or library module. There is one copy per root:
only one version of a library is active, so the version ranges of all modules that require it
must overlap, and the manager's resolver keeps them consistent. A library update is activated
at once, like converters and formats; running processes keep the version they started with.

## Dependencies

The library's own environment is never put on anyone's path: only its `src` is. Write the
library against the standard library, or have every module that uses it list the third-party
package in its own `project.dependencies` (and import it lazily inside the library, so a module
that doesn't need that part doesn't need the package).

## Tests

A library has no conformance suite of its own; test it with ordinary pytest tests. The
[reusable CI workflow](testing.md#ci) clones the `lib.*` (and `fmt.*`) modules a repository
requires into `XFC_MODULE_DIRS`, so the conformance tests of a converter that uses a library run
with it.
