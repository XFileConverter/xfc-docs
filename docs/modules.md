# Managing modules

Everything XFileConverter can convert comes from modules: converters, the formats they share, and
the programs you start (entry points such as `xfc-cli`). The `xfc-cli modules` commands install,
update and remove them. They work inside one folder, the **root**, which holds the Python
runtime, every installed module version and your settings. You can move the root, or copy it to a
USB stick, and it keeps working. The command is `xfc-cli`, see
[Installing](installing.md).

## Installing and removing

```sh
xfc-cli modules                             # installed modules (same as: xfc-cli modules list)
xfc-cli modules search image                # modules in the registries
xfc-cli modules info conv.pillow            # versions, conversions, requirements
xfc-cli modules install conv.pillow
xfc-cli modules install 'conv.pillow>=1.0'  # or conv.pillow@1.0.0
xfc-cli modules uninstall conv.pillow       # --purge also deletes its settings and data
```

Each command shows its plan first (what gets installed, updated or removed, and why) and asks
before going ahead. Pass `-y` to skip the question; without a terminal, `-y` is required.
Requirements are installed along with a module and removed with it when nothing else needs them.

When a conversion has no route, `xfc-cli convert` tells you which module in the registry could do it.

## Updates

```sh
xfc-cli modules check                     # list available updates
xfc-cli modules update                    # update everything (or name modules)
xfc-cli modules rollback conv.pillow      # back to the previous version, and pin it
xfc-cli modules unpin conv.pillow         # let it update again
xfc-cli modules pin conv.pillow           # keep it at the active version
xfc-cli modules channel conv.pillow beta  # pre-releases for one module ("default" resets)
```

For scripts and installers, `xfc-cli modules check --exit-code` exits `0` when everything is up to
date, `10` when updates exist (the list is printed as usual) and `1` when a registry can't be
reached. Offline answers from cached registry data count as `1`, because they may be out of date.

Nothing is installed on its own. Once a day (the manager setting `check_interval_hours`, `0`
turns it off) another `xfc-cli` command checks in the background. When it finds updates, the next
command run in a terminal lists them and asks `Install now? [y/N]`, once per new version; after a
"no", or when not in a terminal, it prints one line instead. To never be asked:
`xfc-cli config set entry.cli ask_to_update false`.

An update is downloaded, verified (sha256, and the build attestation if you turn on
`verify_attestations`; that needs the [GitHub CLI](https://cli.github.com/)) and tested in a
separate process before it is switched on. Converters and formats switch at once, even while
another XFileConverter process is running; that process keeps the versions it started with. Core, the
manager and the CLI itself switch only when no other XFileConverter process runs. Otherwise they stay
staged until the next start, or until you run `xfc-cli modules activate`.

At the next start, the launcher (`xfc-cli`) switches on whatever is staged, as long as no other
XFileConverter process runs, and deletes versions nothing needs any more. When that updated core or the
manager, the launcher starts itself again with the new code first. You don't see any of this; it
is written to `logs/launcher.log`.

Updates also cover the root's own parts: `runtime.uv` (uv, which builds the environments),
`runtime.python` (a newer patch release of the Python runtime, such as 3.13.18 → 3.13.19) and, on
Windows, `runtime.stub` (the `xfc-cli.exe` launcher). The registry decides which versions are
current. uv and the launcher switch at once; the Python runtime switches at the next start when no
other XFileConverter process runs, and the old one is deleted once nothing uses it.

The previous version stays installed, so `rollback` is instant. If an update changed a module's
settings format, rollback also restores your old settings.

## Settings of the manager

```sh
xfc-cli config list xfc.manager
xfc-cli config set xfc.manager channel beta              # pre-releases for every module
xfc-cli config set xfc.manager check_interval_hours 0    # no background checks
xfc-cli config set xfc.manager github_token env:GITHUB_TOKEN
xfc-cli config set xfc.manager verify_attestations true
```

## Settings of the CLI

```sh
xfc-cli config set entry.cli color never         # or always; auto = on a terminal (the default)
xfc-cli config set entry.cli ask_to_update false # only print a line when updates exist
```

`--color auto|always|never` overrides the setting for one command; the `NO_COLOR` and
`FORCE_COLOR` environment variables are honoured in `auto` mode. While a conversion or a download
runs, the CLI shows a progress line on stderr (only on a terminal; `-q` turns it off).

## Other sources

Besides the official registry, modules can come from your own registry index or straight from a
GitHub repository's releases:

```sh
xfc-cli modules source add-registry company https://example.com/xfc/index.json --priority 10
xfc-cli modules source add-module acme.conv.cad acme/xfc-conv-cad --token secret:acme
xfc-cli modules source list
xfc-cli modules source remove company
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
xfc-cli modules secret set acme         # asks for the token, stores it as secret:acme
xfc-cli modules secret remove acme
```

The manager's `github_token` is used for every GitHub request that has no token of its own.

## Housekeeping

```sh
xfc-cli modules verify                  # check that every installed version is complete and intact
xfc-cli modules repair                  # finish interrupted installs, rebuild missing environments
xfc-cli modules gc                      # delete versions and downloads nothing uses
```

`gc` keeps the active, staged and previous version of every module, and anything a running XFileConverter
process still uses.

## When `xfc-cli` itself is broken

If the CLI crashes right after an update of the CLI, core or the manager, the launcher says so
and offers to go back (on a terminal it asks; otherwise it prints the command). The launcher has a
few commands of its own that work even when the CLI can't start:

```sh
xfc-cli --xfc-launcher status              # versions (active, staged, previous) and running processes
xfc-cli --xfc-launcher rollback entry.cli  # back to the previous version of a module, and pin it
xfc-cli --xfc-launcher activate            # switch on staged versions now
xfc-cli --xfc-launcher repair              # same as xfc-cli modules repair, plus the launcher files
```

Only `--xfc-launcher` as the very first argument is taken by the launcher; everything else goes to
the CLI unchanged.

## Repairing a folder

The launcher files (`xfc-cli`, `xfc-cli.cmd`) never change. They read which Python, core and
manager to start from `state/launch.ptr`, which the manager rewrites after every update. Don't
edit or delete it. If it's gone anyway, the launcher can't start and says so. Recreate it with the
root's own Python. Take the versions from the `active` entries of `xfc.core` and `xfc.manager` in
`state/installed.json`, and the runtime from its `runtime` entry:

```sh
cd /path/to/the/folder
runtime/python-3.13.18/bin/python3 -I -c "import sys; sys.path[0:0] = ['modules/xfc/core/0.3.0/src', 'modules/xfc/manager/0.2.0/src']; from xfc_manager.__main__ import main; sys.exit(main(['repair', '.']))"
```

On Windows the interpreter is `runtime\python-3.13.18\python.exe`; the rest is the same.
