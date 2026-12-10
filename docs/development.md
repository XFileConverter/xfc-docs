# Development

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
2. Implement the code in `src/<package>/` and add tests.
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

The site is built with [MkDocs](https://www.mkdocs.org) and
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) from the
[xfc-docs](https://github.com/XFileConverter/xfc-docs) repository. Pages are Markdown files in
`docs/`; diagrams can be written in [Mermaid](https://mermaid.js.org) code blocks.

```sh
cd xfc-docs
uv run mkdocs serve        # live preview at http://127.0.0.1:8000
```

Every push to `main` rebuilds and publishes the site. Every page has an edit button that opens the
file on GitHub.
