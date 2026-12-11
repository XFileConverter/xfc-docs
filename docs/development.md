# Development

This page is for **maintainers** working on many repositories at once. To write a module of your
own, follow [Making a module](making-modules.md): the devkit does everything from a normal
installation.

## Workspace

All repositories are cloned side by side into one folder; the
[xfc-dev](https://github.com/XFileConverter/xfc-dev) tool works across all of them.

```sh
# tools: git, GitHub CLI (gh), uv, copier
gh auth login
uv tool install copier

mkdir XFileConverter && cd XFileConverter
gh repo clone XFileConverter/xfc-dev
./xfc-dev/xfcdev.py clone-all
./xfc-dev/xfcdev.py status
```

## Creating a module

```sh
./xfc-dev/xfcdev.py new-module converter pillow -d "Raster images via Pillow"
```

This renders [xfc-module-template](https://github.com/XFileConverter/xfc-module-template),
locks dependencies, makes the first commit, creates the public repository, pushes and applies the
standard settings. Then:

1. Fill in `[tool.xfc]` in `pyproject.toml` (formats, conversions, config). See the
   [manifest reference](conventions.md#manifest-reference-pyprojecttoml-schema-1).
2. Implement the code in `src/<package>/` and add tests. Converters add the conformance suite in
   `tests/test_conformance.py` and sample files in `tests/samples/`:

    ```python
    from xfc_core.testing import conformance_tests

    globals().update(conformance_tests())
    ```

    It starts the module in real workers and runs every declared conversion that has a sample of
    its source format. Format modules the converter requires are found as sibling checkouts
    (`../xfc-format-raster`).
3. Release it (below).
4. Register it: open a
   [registry request](https://github.com/XFileConverter/xfc-registry/issues/new?template=register-module.yml)
   or add `modules/<id>.toml` to xfc-registry yourself.

Inside a module repo:

```sh
uv sync                          # dev environment (includes xfc-core from git)
uv run pytest
uvx ruff check . && uvx ruff format .
```

## Running everything from the workspace

```sh
./xfc-dev/xfcdev.py dev-root                                  # link every local module, uv sync them
./xfc-dev/xfcdev.py run -- convert photo.png -t webp -O quality=80
./xfc-dev/xfcdev.py run -- routes png webp                    # the route and its options
```

The dev root (`<workspace>/.xfc-root`) is an install root whose `state/installed.json` points at
the local checkouts instead of downloaded versions. `run` starts the CLI the way the launcher will:
the base Python with `-I`, core's boot shim, and each module's own `.venv` as its package
container. Run `dev-root` again after cloning or creating a module. The manager is linked too, so
`./xfc-dev/xfcdev.py run -- modules …` works against the dev root (installing a published module
into it downloads that module next to the linked ones).

To try a real root built from published releases:

```sh
cd xfc-manager
uv run python -m xfc_manager init ~/xfc-test                  # runtime, core, manager, default modules
~/xfc-test/xfc-cli convert photo.png -t webp
uv run python -m xfc_manager init ~/xfc-local --registry http://localhost:8000/index.json   # a locally served index
```

## Releasing

```sh
./xfc-dev/xfcdev.py release xfc-conv-pillow 0.2.0      # or 0.3.0rc1 for the beta channel
```

This sets `project.version`, re-locks, validates the manifest, commits, tags `v0.2.0` and, after
you confirm, pushes. CI then tests, builds, attests and publishes the release, and the registry
picks it up within minutes. Only repository admins can push release tags.

## Template changes

After changing xfc-module-template, apply the change to existing modules:

```sh
./xfc-dev/xfcdev.py update-template --all     # then review `git diff` in each repo and commit
```

## Writing these docs

The site is built with [Zensical](https://zensical.org) from the
[xfc-docs](https://github.com/XFileConverter/xfc-docs) repository (configuration: `zensical.toml`). Pages are Markdown files in
`docs/`; diagrams can be written in [Mermaid](https://mermaid.js.org) code blocks.

```sh
cd xfc-docs
uv run zensical serve      # live preview at http://localhost:8000
```

Every push to `main` rebuilds and publishes the site. Every page has an edit button that opens the
file on GitHub.
