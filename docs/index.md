# XFileConverter

XFileConverter is a universal file converter made of independent, self-updating modules.
Core, manager, CLI, every converter and every internal format each live in their own
repository, release independently, and are installed and updated by the manager from a central
[registry](https://xfileconverter.github.io/xfc-registry/).

```mermaid
flowchart LR
    subgraph GitHub["GitHub organization"]
        REG["xfc-registry<br/>modules/*.toml → index.json"]
        MODS["module repos<br/>xfc-core, xfc-cli, xfc-conv-*, …"]
    end
    MODS -- "tag vX.Y.Z → release<br/>module.zip + xfc-manifest.json" --> REG
    subgraph Install["Installation (any folder)"]
        L["launcher"] --> E["entry point (CLI)"]
        E -- "check / stage / activate" --> M["manager"]
        E --> C["core: planner + workers"]
        C --> W1["converter worker"] & W2["converter worker"]
    end
    M -- "reads index.json,<br/>downloads releases" --> REG
```

## Where to start

<div class="grid cards" markdown>

- **[Installing](installing.md)**: one command on Windows, macOS or Linux; no Python needed.
- **[Managing modules](modules.md)**: installing, updating and rolling back modules.
- **[Architecture](architecture.md)**: how the system fits together: modules, installed layout,
  manifests, registry, environments, updates, internal formats, executables.
- **[Conventions](conventions.md)**: naming, versions and releases, the full manifest
  reference, repository layout, organization setup.
- **[Making a module](making-modules.md)**: step by step from an idea to an installable
  converter, with the devkit.
- **[Reference](reference/index.md)**: the converter, format and entry-point APIs, settings,
  testing, and the generated `xfc_core` API.
- **[Development](development.md)**: the maintainers' workspace with every repository.
- **[Module registry](https://xfileconverter.github.io/xfc-registry/)**: browse installable
  modules and find which ones convert X to Y.
- **[Repository status](https://xfileconverter.github.io/repos/)**: releases, CI, issues and pull
  requests of every repository on one page.

</div>

## Repositories

| Repository | Purpose |
|---|---|
| [.github](https://github.com/XFileConverter/.github) | Reusable CI/release workflows, CI scripts, org defaults |
| [xfc-module-template](https://github.com/XFileConverter/xfc-module-template) | Copier template for every module |
| [xfc-registry](https://github.com/XFileConverter/xfc-registry) | The list of installable modules |
| [xfc-dev](https://github.com/XFileConverter/xfc-dev) | Workspace tool for developers |
| [xfc-docs](https://github.com/XFileConverter/xfc-docs) | This site |
| [xfileconverter.github.io](https://github.com/XFileConverter/xfileconverter.github.io) | [Home page](https://xfileconverter.github.io/), shared site header/footer, [repository status](https://xfileconverter.github.io/repos/) |
| [xfc-distribution](https://github.com/XFileConverter/xfc-distribution) | Install scripts and ready-to-run bundles |
| [xfc-launcher-stub](https://github.com/XFileConverter/xfc-launcher-stub) | Native Windows launcher (`xfc-cli.exe`) |
| [xfc-devkit](https://github.com/XFileConverter/xfc-devkit) | Developer kit for module authors (`entry.devkit`) |
| xfc-core, xfc-manager, xfc-cli, xfc-conv-\*, xfc-format-\* | The modules |
