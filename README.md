# xfc-docs

Source of the XFileConverter documentation: **<https://xfileconverter.github.io/xfc-docs/>**

Pages are Markdown files in [`docs/`](docs/), built with MkDocs + Material for MkDocs.
Every push to `main` publishes the site (see [`.github/workflows/docs.yml`](.github/workflows/docs.yml)).

```sh
uv run mkdocs serve           # live preview at http://127.0.0.1:8000
uv run mkdocs build --strict  # what CI runs
```

Add a page by creating `docs/<name>.md` and listing it under `nav:` in [`mkdocs.yml`](mkdocs.yml).
