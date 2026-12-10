# XFileConverter documentation

- [**Architecture**](architecture.md): how the system is put together. Covers modules, layout,
  manifests, registry, environments, updates, internal formats and distribution.
- [**Conventions**](conventions.md): naming, versions and releases, the full manifest
  reference, repository layout and organization setup.

## Repositories

| Repository | Purpose |
|---|---|
| [.github](https://github.com/XFileConverter/.github) | Reusable CI/release workflows, CI scripts, org defaults |
| [xfc-module-template](https://github.com/XFileConverter/xfc-module-template) | Copier template for every module |
| [xfc-registry](https://github.com/XFileConverter/xfc-registry) | The list of installable modules ([browse](https://xfileconverter.github.io/xfc-registry/)) |
| [xfc-dev](https://github.com/XFileConverter/xfc-dev) | Workspace tool for developers |
| xfc-core, xfc-manager, xfc-cli, xfc-conv-*, xfc-format-* | The modules (created with `xfcdev.py new-module`) |

## Quick start for developers

```sh
mkdir XFileConverter && cd XFileConverter
gh repo clone XFileConverter/xfc-dev
./xfc-dev/xfcdev.py clone-all
```
