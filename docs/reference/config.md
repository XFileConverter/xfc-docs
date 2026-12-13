# Module settings

Every module can have persistent settings that the user changes and that survive updates, such
as a default quality or the path of an external program. They are declared in the manifest,
stored per root, and read through the module's context. Per-job choices belong in
[conversion options](converters.md#options) instead.

## Declaring settings

```toml
[tool.xfc.config]
schema-version = 1
[tool.xfc.config.fields]
default_quality = { type = "int", default = 90, min = 1, max = 100, label = "Default quality" }
backend = { type = "enum", choices = ["fast", "best"], default = "best", label = "Backend" }
api_token = { type = "str", default = "", label = "API token", secret = true }
```

The field spec is shared with conversion options; see
[`[tool.xfc.config]`](../conventions.md#toolxfcconfig) for the keys. The validator requires:
`snake_case` names; a `type` of `str`, `path`, `int`, `float`, `bool` or `enum`; a `default`
that is itself valid; `choices` for `enum`; `min` and `max` only on `int` and `float`. A
missing `label` is a warning, since entry points show it. A `path` field holds a string; nothing
checks that the path exists.

## Where they are stored

`<root>/config/<module id>.toml` holds `schema-version` and only the values that differ from
their default:

```toml
schema-version = 1
default_quality = 80
```

Because defaults are not written, a later version that changes a default changes it for everyone
who never touched the setting. The file lives outside the version directories, so updates keep
it; `xfc-cli modules uninstall --purge` deletes it.

Users change settings with the CLI, which parses and validates the text by the field's type
(`bool` accepts `true/false`, `yes/no`, `on/off`, `1/0`):

```sh
xfc-cli config list conv.example
xfc-cli config set conv.example default_quality 80
xfc-cli config reset conv.example default_quality      # or all settings: omit the key
```

## Reading them at runtime

A converter reads `self.ctx.config`: a read-only mapping with every field, validated, defaults
filled in.

```python
def convert(self, job: Job, progress: Progress) -> Result:
    backend = self.ctx.config["backend"]          # "fast" or "best"
    ...
```

Options always arrive with their declared defaults filled in, so a setting can't serve as the
fallback for an option of the same conversion; use one or the other.

- Settings are loaded on first access and then cached for the life of the process. A worker
  lives as long as the engine that started it, so a changed setting applies from the next engine
  session (for the CLI: the next command).
- Keys in the file that the schema doesn't know are ignored. A value that doesn't validate makes
  the load fail with `ConfigError`, which in a worker fails the conversion with that message.
- Entry points build a `ModuleContext` themselves; see
  [Entry points](entrypoints.md#settings). Code without a context can call
  `xfc_core.config.load_config(root, manifest, migrate=None)`, which returns the same values as a
  plain dict.

## Secret values

Declare tokens, passwords and API keys with `secret = true`. Users then store a **reference**
instead of the value, so the module's config file never contains the secret:

| Reference | Resolves to |
|---|---|
| `secret:NAME` | `NAME` in `config/secrets.toml` (written with mode 0600 by `xfc-cli modules secret set NAME`) |
| `env:NAME` | the environment variable `NAME` |
| `file:PATH` | the first line of a file (relative paths start at the root) |
| `keyring:NAME` | the system keyring (service `xfc`), if the optional `keyring` package is importable |

```sh
xfc-cli modules secret set deepl          # asks for the value
xfc-cli config set conv.deepl api_key secret:deepl
```

In the module, read the resolved value with `self.ctx.secret("api_key")` (`None` when empty).
A reference that can't be resolved raises `ConfigError`, so a misconfigured secret fails
loudly instead of silently becoming empty. A plain value still works and is returned unchanged,
but it is stored in plain text: `xfc-cli config set` warns about it. Display (`xfc-cli config list`/`get`,
`Schema.redact()`) masks plain values as `***` and shows references as they are. The resolver is
`xfc_core.secrets.resolve(value, root)` (core 0.5); the manager resolves its own `github_token`
the same way.

## Migrating settings

When a new version changes the meaning or the type of a setting:

1. Raise `schema-version` in `[tool.xfc.config]`.
2. Define `migrate_config` in the module's **top-level package** (`src/<package>/__init__.py`):

```python
def migrate_config(old: dict, from_version: int) -> dict:
    """Stored values of schema ``from_version`` → values of the current schema."""
    new = dict(old)
    if from_version < 2 and "quality" in new:      # 1 → 2: renamed
        new["default_quality"] = new.pop("quality")
    return new
```

What happens:

- Boot looks the function up as `<package>.migrate_config` and gives it to the module's context.
  The first time a process of the new version loads the settings and finds an older
  `schema-version`, it calls `migrate_config(values, stored_version)`, validates the result
  leniently (values that no longer validate, and unknown keys, are dropped with a warning in the
  log), and writes the file back with the new `schema-version`.
- If the hook raises, loading fails with `ConfigError` and the file is left unchanged.
- Without a hook, the same lenient validation runs: values that still validate are kept, the rest
  fall back to their defaults.
- A file with a **newer** `schema-version` than the running version knows is refused with
  `ConfigError` (for example after an older version was installed by hand).
- Before activating a version that raises `schema-version`, the manager copies the current file
  to `state/config-backup/<module id>@<old version>.toml`; `xfc-cli modules rollback` puts it back.

Processes that show or change *another* module's settings, such as the CLI's `xfc-cli config`
commands, can't import that module's hook. Before loading, they call
`xfc_core.config.migrate_in_module(root, manifest)` (core 0.5): when the stored settings are
older, it starts the module in core's `config` boot mode, which loads them with the module's own
hook and saves the result. So the hook always runs, whoever reads the settings first.
