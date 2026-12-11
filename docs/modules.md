# Managing modules

Everything XFileConverter can convert comes from modules: converters, the formats they share, and
the programs you start (entry points such as `xfc-cli`). The `xfc modules` commands install,
update and remove them. They work inside one folder, the **root**, which holds the Python
runtime, every installed module version and your settings. You can move the root, or copy it to a
USB stick, and it keeps working.

## Installing and removing

```sh
xfc modules                         # installed modules (same as: xfc modules list)
xfc modules search image            # modules in the registries
xfc modules info xfc.conv.pillow    # versions, conversions, requirements
xfc modules install xfc.conv.pillow
xfc modules install 'xfc.conv.pillow>=0.2'   # or xfc.conv.pillow@0.2.1
xfc modules uninstall xfc.conv.pillow        # --purge also deletes its settings and data
```

Each command shows its plan first (what gets installed, updated or removed, and why) and asks
before going ahead. Pass `-y` to skip the question; without a terminal, `-y` is required.
Requirements are installed along with a module and removed with it when nothing else needs them.

When a conversion has no route, `xfc convert` tells you which module in the registry could do it.

## Updates

```sh
xfc modules check                   # list available updates
xfc modules update                  # update everything (or name modules)
xfc modules rollback xfc.conv.pillow   # back to the previous version, and pin it
xfc modules unpin xfc.conv.pillow      # let it update again
xfc modules pin xfc.conv.pillow 0.1.0  # stay at a version
xfc modules channel xfc.conv.pillow beta   # pre-releases for one module ("default" resets)
```

Nothing is installed on its own. Once a day (the manager setting `check_interval_hours`, `0`
turns it off) another `xfc` command checks in the background and prints one line when updates
exist.

An update is downloaded, verified (sha256, and the build attestation if you turn on
`verify_attestations`; that needs the [GitHub CLI](https://cli.github.com/)) and tested in a
separate process before it is switched on. Converters and formats switch at once, even while
another `xfc` process is running; that process keeps the versions it started with. Core, the
manager and the CLI itself switch only when no other `xfc` process runs. Otherwise they stay
staged until the next start, or until you run `xfc modules activate`.

The previous version stays installed, so `rollback` is instant. If an update changed a module's
settings format, rollback also restores your old settings.

## Settings of the manager

```sh
xfc config list xfc.manager
xfc config set xfc.manager channel beta              # pre-releases for every module
xfc config set xfc.manager check_interval_hours 0    # no background checks
xfc config set xfc.manager github_token env:GITHUB_TOKEN
xfc config set xfc.manager verify_attestations true
```

## Other sources

Besides the official registry, modules can come from your own registry index or straight from a
GitHub repository's releases:

```sh
xfc modules source add-registry company https://example.com/xfc/index.json --priority 10
xfc modules source add-module acme.conv.cad acme/xfc-conv-cad --token secret:acme
xfc modules source list
xfc modules source remove company
```

They are stored in `config/sources.toml`, which you can also edit by hand. When two sources offer
the same module, the one with the higher priority wins (the official registry has priority 0).
Only the official registry can provide core, the manager and entry points; a single-repo source
can replace one of them only with `--confirm-core-override`.

### Tokens

Private repositories, and more than GitHub's 60 anonymous requests per hour, need a token. You
never store the token itself in a source, only a reference to it:

| Reference      | Where the token is                                            |
| -------------- | ------------------------------------------------------------- |
| `env:NAME`     | the environment variable `NAME`                               |
| `file:PATH`    | a file containing only the token                              |
| `keyring:NAME` | the OS keyring (if the Python `keyring` package is available) |
| `secret:NAME`  | `config/secrets.toml`, readable only by you                   |

```sh
xfc modules secret set acme         # asks for the token, stores it as secret:acme
xfc modules secret remove acme
```

The manager's `github_token` is used for every GitHub request that has no token of its own.

## Housekeeping

```sh
xfc modules verify                  # check that every installed version is complete and intact
xfc modules repair                  # finish interrupted installs, rebuild missing environments
xfc modules gc                      # delete versions and downloads nothing uses
```

`gc` keeps the active, staged and previous version of every module, and anything a running `xfc`
process still uses.
