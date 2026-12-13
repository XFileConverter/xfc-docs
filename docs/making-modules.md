# Making a module

This guide takes you from nothing to a converter that anyone can install with
`xfc-cli modules install`. It uses the **devkit** (`xfc-devkit`), a program you add to an ordinary
XFileConverter installation. It handles the repository, the manifest, the environment, testing,
GitHub and releases, so you can concentrate on the conversion code.

!!! summary "The whole flow"

    ```sh
    xfc-cli modules install entry.devkit         # once
    xfc-devkit new converter NAME                # 1. create the repository
    xfc-devkit add format / add conversion       # 2. declare what it does
    # write src/…/plugin.py, put samples into tests/samples/
    xfc-devkit test                              # 3. test
    xfc-devkit try FILE -t EXT                   # 4. try it for real (debug: xfc-devkit debug)
    xfc-devkit check                             # 5. what CI will check
    xfc-devkit publish                           # 6. GitHub repository
    xfc-devkit release 0.1.0                     # 7. release
    xfc-devkit register                          # 8. make it installable for everyone
    ```

## Before you start

**Which kind of module?** Almost always a **converter**: it turns one or more formats into
others. The other kinds exist for specific reasons:

| Kind | Make one when… | Example |
|---|---|---|
| converter (`conv.*`) | you can convert format A to format B | `conv.pillow`: PNG, JPEG, WebP… |
| format (`fmt.*`) | several converters should pass decoded data in memory, e.g. a pixel buffer, instead of files | `fmt.raster` (`xfc/raster`) |
| entry point (`entry.*`) | you're writing a program users start, such as a GUI | `entry.cli`, `entry.devkit` |
| library (`lib.*`) | several modules share Python code | (none yet) |

If an internal format already exists for your kind of data (`xfc/raster` for images), use it.
Decode into it and encode out of it, and your converter combines with every other converter
that does the same. See [Formats](reference/formats.md#how-converters-use-it).

**What you need:**

- An XFileConverter installation ([Installing](installing.md)). The devkit uses its Python, uv and
  core, so you test exactly what users run.
- [git](https://git-scm.com/downloads), with your name and email set
  (`git config --global user.name "…"` / `user.email "…"`).
- A GitHub account and the [GitHub CLI](https://cli.github.com) (`gh auth login`). It is only
  needed for `publish`; you can also create the repository on the website.
- Basic Python. A converter is one class with one method.

## Step 0: install the devkit

```sh
xfc-cli modules install entry.devkit
```

The devkit is a module like any other. It sits in your installation folder next to `xfc-cli`
and updates with `xfc-cli modules update`. On Windows the folder is on your `Path`, so
`xfc-devkit` works in a new terminal. On Linux and macOS the installer only linked `xfc-cli`, so
add a link for the devkit too:

```sh
ln -s ~/.local/share/xfileconverter/xfc-devkit ~/.local/bin/xfc-devkit
xfc-devkit doctor
```

`doctor` checks git, the GitHub CLI, uv and the installation's Python, and prints the fix for
anything missing.

## Step 1: create the repository

```sh
cd ~/projects
xfc-devkit new
```

It asks for:

| Question | Meaning |
|---|---|
| Kind | converter, format, entrypoint or library |
| Short name | lowercase letters, digits and dashes. `heif` gives the module id `conv.heif`, repository `xfc-conv-heif` and package `xfc_conv_heif` ([naming rules](conventions.md)) |
| Description | one line, shown in the registry and in `xfc-cli modules search` |
| License | MIT by default. If you build on a GPL library, choose GPL-3.0-or-later |
| Author | the copyright holder named in the license |
| GitHub owner | your user name, or an organization you can create repositories in |

Every answer can also be given as an option, e.g.
`xfc-devkit new converter heif -d "HEIF/HEIC images via pillow-heif" --owner your-name`.

The devkit renders [xfc-module-template](https://github.com/XFileConverter/xfc-module-template),
locks the development dependencies, builds `.venv` for the installation's Python and makes the
first git commit. You get:

```text
xfc-conv-heif/
├── pyproject.toml            # package metadata + the manifest ([tool.xfc])
├── uv.lock                   # pinned dev dependencies (committed)
├── src/xfc_conv_heif/
│   ├── __init__.py
│   └── plugin.py             # your converter class
├── tests/
│   ├── test_module.py        # identity and import checks
│   ├── test_conformance.py   # core's conformance suite
│   └── samples/              # small sample files for the conformance suite
├── .github/workflows/
│   ├── ci.yml                # tests on Linux + Windows on every push
│   ├── ci-macos.yml          # macOS tests (advisory: failures are warnings)
│   └── release.yml           # on a vX.Y.Z tag: test, build, publish the release
├── .github/dependabot.yml
├── .copier-answers.yml       # lets `xfc-devkit update-template` pull template changes
├── README.md, LICENSE
```

Don't rename the repository, the package or the module id afterwards: they are tied together
([conventions](conventions.md)).

## Step 2: declare what the module does

The manifest (`[tool.xfc]` in `pyproject.toml`) tells XFileConverter which formats your module
knows and which conversions it can do. The planner chains converters from these declarations, so
your code is only ever called for conversions you declared. You can edit the file by hand
([manifest reference](conventions.md#manifest-reference-pyprojecttoml-schema-1)) or let the devkit
write correct entries:

```sh
cd xfc-conv-heif
xfc-devkit add format          # asks: id, label, category, extensions, signature
xfc-devkit add conversion      # asks: from, to, cost, options
xfc-devkit add setting         # optional: a persistent setting users can change
xfc-devkit info                # shows what is declared
```

**Formats.** A format id is a MIME type (`image/heic`). Type just an extension at the prompt
(`heic`) and the devkit looks it up among the formats your installation and the registry already
know. Declarations from all modules are merged, so declare only what you know: extensions, and
the *signature* (magic bytes) that identifies the file by content. A HEIC file has `ftypheic` at
offset 4, which is `4:6674797068656963`. `??` matches any byte.

**Conversions.** One entry lists source and target formats; every source/target pair becomes an
edge in the planner's graph. `cost` (default 1) steers the planner when several routes exist:
give lossy or slow conversions a higher cost. Using an internal format such as `xfc/raster` makes
the devkit add the format module (`fmt.raster`) to `[tool.xfc.requires]`.

**Options and settings.** *Options* are per conversion (`-O quality=80` on the command line).
*Settings* are persistent per installation (`xfc-cli config set conv.heif …`). Both use the same
field spec: `type` (str, int, float, bool, enum, path), `default`, `label`, `help`, `min`, `max`
and `choices`.

The result, for a HEIC decoder:

```toml
[tool.xfc.requires]
"xfc.core" = ">=1.0,<2"
"fmt.raster" = ">=1.0,<2"

[[tool.xfc.formats]]
id = "image/heic"
label = "HEIC image"
category = "image"
extensions = ["heic", "heif"]
magic = [{ offset = 4, hex = "6674797068656963" }]

[[tool.xfc.conversions]]
from = ["image/heic"]
to = ["xfc/raster"]
```

Every change is validated with your installation's core; an invalid entry is rejected and
`pyproject.toml` stays as it was.

**Python packages** your converter needs go into `[project] dependencies` as usual (e.g.
`"pillow-heif>=0.20"`). The manager installs them into the module's own environment. Never list
XFileConverter modules there: those go into `[tool.xfc.requires]`.

## Step 3: write the converter

`src/xfc_conv_heif/plugin.py` already contains the class. Fill in `convert`:

```python
from xfc_core.converter import Converter, Job, Progress, Result


class HeifConverter(Converter):
    """HEIF/HEIC images via pillow-heif"""

    def convert(self, job: Job, progress: Progress) -> Result:
        import pillow_heif
        from xfc_format_raster import Raster  # the xfc/raster API class (from fmt.raster)

        progress.update(0.1, "decoding")
        image = pillow_heif.open_heif(job.input_path).to_pillow().convert("RGBA")
        progress.update(0.9)
        return Result(object=Raster.single(image.width, image.height, "RGBA", image.tobytes()))
```

(An illustration: a real HEIC decoder would also keep the colour profile and EXIF data, which
`Raster` carries as `icc_profile` and `exif`. `conv.pillow` then encodes the raster to PNG, JPEG
or WebP: the route `image/heic → xfc/raster → image/png` uses both modules.)

The essentials (all in the [Converters reference](reference/converters.md)):

- `job.source` / `job.target`: the format ids of this step. `job.input` is a `Path`, or an
  object when the source is an internal format. Write file targets to `job.output`; return
  internal targets as `Result(object=…)`.
- `job.options`: the validated options of this conversion, defaults filled in.
- `self.ctx.config`: the module's settings. `self.ctx.log` is its logger, and
  `self.ctx.cache_dir` / `data_dir` are its own folders.
- Report progress with `progress.update(fraction, message)`. In long loops, call
  `progress.check()` so the user can cancel.
- Raise an exception to fail. The message reaches the user.
- Override `probe()` if the converter needs something that may be missing (an external program,
  a codec), so the planner can route around it.

Each conversion runs in a separate worker process, with your package, your dependencies and the
modules you require on its path.

## Step 4: test it

Put one or more **small** sample files per source format into `tests/samples/` (a few KB each),
then:

```sh
xfc-devkit test                 # extra pytest arguments after --, e.g. xfc-devkit test -- -k heic -x
```

This builds `.venv`, then runs pytest. The **conformance suite** (`tests/test_conformance.py`)
validates the manifest, starts your module in a real worker, calls `probe()` and runs every
declared conversion that has a sample of its source format. Conversions into an internal format
are chained with your conversions out of it. It checks that the outputs exist and are recognised
as the target format. Format modules you require (e.g. `fmt.raster`) are taken from your
installation, which the devkit offers to install if they're missing. Add your own unit tests next
to it ([Testing](reference/testing.md)).

## Step 5: try it for real, and debug

```sh
xfc-devkit try photo.heic -t png              # through your installation, with this checkout
xfc-devkit try photo.heic -t png -O quality=80 --only -v
xfc-devkit debug photo.heic -t png --pdb      # in one process, with the debugger
```

**`try`** *links* the checkout into your installation (`xfc-devkit link`) and converts through the
normal engine. It shows the detected format, the planned route, progress and the result. `--only`
keeps other converters off the route, and `-v` shows the workers' log. While the checkout is
linked, `xfc-cli` and every other program of the installation use your code; `xfc-devkit unlink`
brings back the released version (if one was installed).

**`debug`** runs your module's conversion steps inside the devkit's own process, the way a
worker would. `breakpoint()`, `print()` and `--pdb` (post-mortem on an exception) work. It
covers routes your module handles on its own; use `try` for longer chains.

`xfc-devkit check` runs what CI checks before the tests: the manifest, ruff (lint and format;
`--fix` applies fixes), whether `uv.lock` is current, and whether everything the manifest names
imports in the real runtime.

## Step 6: put it on GitHub

```sh
git add -A && git commit -m "HEIC decoding"
xfc-devkit publish
```

`publish` creates the public repository named in `[project.urls] Repository` with the GitHub CLI,
pushes `main` and adds the topics `xfc-module` and `xfc-converter`. Without the GitHub CLI, create
an empty public repository with that name on github.com, then
`git remote add origin https://github.com/OWNER/xfc-conv-heif.git && git push -u origin main`.

From now on, **every push runs CI** (Actions tab):

| Workflow | Runs | Blocks a release? |
|---|---|---|
| `CI` | manifest validation, ruff, lock check; tests on Linux and Windows, Python 3.13 and 3.14 | yes |
| `CI (macOS, advisory)` | the same tests on macOS | no: macOS runners are scarce, so failures are warnings |
| `Release` | on a `vX.Y.Z` tag: tests, then builds and publishes the release | it *is* the release |

These are thin callers of the shared workflows in
[XFileConverter/.github](https://github.com/XFileConverter/.github). Repositories outside the
organization can use them too; nothing needs configuring and no secrets are needed.

## Step 7: release

```sh
xfc-devkit release 0.1.0
```

This checks that `main` is clean and up to date, sets `project.version`, re-locks, validates,
commits "Release v0.1.0", makes an annotated tag and, after you confirm, pushes both. The
`Release` workflow then:

1. runs the tests (Linux and Windows),
2. builds `module.zip` (your `src/`, `pyproject.toml`, the locked runtime dependencies as
   `pylock.toml`, README and LICENSE), `xfc-manifest.json` and `SHA256SUMS`,
3. attests the build (GitHub artifact attestation) and publishes the GitHub release.

Versions are `MAJOR.MINOR.PATCH`. Start below 1.0.0 (0.1.0, 0.2.0…) while the module is young;
bump the minor version for incompatible changes. A pre-release such as `0.2.0rc1` (also `a1`, `b1`)
goes to the **beta channel**: only users who opted in get it
([versions](conventions.md#versions-and-releases)).

## Step 8: register it

```sh
xfc-devkit register
```

This opens the [registry request form](https://github.com/XFileConverter/xfc-registry/issues/new?template=register-module.yml)
with your module's id, kind, repository and description filled in. Tick the platforms and submit.
A bot turns the form into a pull request that adds `modules/conv.heif.toml` to
[xfc-registry](https://github.com/XFileConverter/xfc-registry); validation checks your releases,
and a maintainer merges it. Then:

```sh
xfc-cli modules search heic
xfc-cli modules install conv.heif
```

You register once. Every later release you publish is picked up by the registry by itself, at
the latest within the hour (within minutes for repositories in the XFileConverter organization),
and users get it with `xfc-cli modules update`.

## Keeping it up to date

| Task | How |
|---|---|
| New version | change code, `xfc-devkit test`, commit, push, `xfc-devkit release 0.1.1` |
| Template improvements (CI, settings) | `xfc-devkit update-template`, review `git diff`, commit |
| Dependency updates | Dependabot opens pull requests; CI tests them |
| New core features | raise the `"xfc.core"` requirement, `uv lock --upgrade-package xfc-core` |
| Settings changed incompatibly | bump `schema-version` and add `migrate_config` ([Module settings](reference/config.md#migrating-settings)) |
| Retire a module | set `deprecated = "reason"` in its registry entry (registry form) |
| CI status of all modules | [Repository status](https://xfileconverter.github.io/repos/) |

## Without the devkit

Everything the devkit does is plain tooling: copier, uv, git and gh. In a workspace with all
repositories cloned, `./xfc-dev/xfcdev.py new-module` and `xfcdev.py release` do the same for
maintainers ([Development](development.md)). By hand:

```sh
uvx copier copy gh:XFileConverter/xfc-module-template xfc-conv-heif
cd xfc-conv-heif && git init -b main && uv lock && git add -A && git commit -m "Initial scaffold"
uv run pytest
uvx ruff check . && uvx ruff format .
uv run python -m xfc_core.manifest validate .
xfc-cli modules link .            # use it in an installation (unlink: xfc-cli modules unlink conv.heif)
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `xfc-devkit: command not found` | Linux/macOS: create the link from step 0; `xfc-devkit doctor` prints it |
| conformance tests are skipped: "no sample … matches" | add a sample whose content and extension match a declared source format |
| "required module checkouts not found" | let `xfc-devkit test` install the required format module, or clone it next to your repository |
| `try` shows a route without your module | another module is cheaper: use `--only`, or lower your `cost` |
| CI fails on `uv lock --check` | run `xfc-devkit test` (it re-locks) and commit `uv.lock` |
| macOS CI is red | it's advisory; releases don't wait for it, but have a look |
| release run fails "tag does not match version" | tag and `project.version` must agree; `xfc-devkit release` handles both |
| module is registered but its new release isn't offered | wait for the next registry refresh (hourly); check the registry's [Repos page](https://xfileconverter.github.io/repos/) |
