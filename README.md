# xfc-docs

Source of the XFileConverter documentation: **<https://xfileconverter.github.io/xfc-docs/>**

Pages are Markdown files in [`docs/`](docs/), built with [Zensical](https://zensical.org) (configured in [`zensical.toml`](zensical.toml)).
Every push to `main` publishes the site (see [`.github/workflows/docs.yml`](.github/workflows/docs.yml)).

```sh
uv run zensical serve           # live preview at http://localhost:8000
uv run zensical build --strict  # what CI runs
```

Add a page by creating `docs/<name>.md` and listing it in `nav` in [`zensical.toml`](zensical.toml).
