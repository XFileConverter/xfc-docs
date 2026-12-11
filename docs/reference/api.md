# API reference (xfc_core)

Generated from the docstrings of [xfc-core](https://github.com/XFileConverter/xfc-core) (`main`).
Only the modules that module authors use are listed; the rest of the package (boot, worker, host,
protocol, state, instances, locks) is internal to core and the manager. The guides in this section
explain how the pieces fit together:
[converters](converters.md), [formats](formats.md), [entry points](entrypoints.md),
[settings](config.md), [testing](testing.md).

Core is standard-library only. At runtime the manager puts it on the path of every process; for
development it is a dev dependency taken from git (see [Development](../development.md)).

## Converter API

::: xfc_core.converter
    options:
      heading_level: 3
      members:
        - Converter
        - Job
        - Result
        - Progress
        - Availability

::: xfc_core.context
    options:
      heading_level: 3

## Errors

::: xfc_core.errors
    options:
      heading_level: 3

## Engine (entry points)

::: xfc_core.engine
    options:
      heading_level: 3
      members:
        - Engine
        - ProgressEvent
        - ConversionReport
        - check_outputs

::: xfc_core.root
    options:
      heading_level: 3
      members:
        - Root
        - atomic_write

::: xfc_core.detect
    options:
      heading_level: 3
      members:
        - Detection
        - detect
        - detect_bytes

::: xfc_core.planner
    options:
      heading_level: 3
      members:
        - Route
        - Run
        - Edge
        - Step
        - Graph

::: xfc_core.formats
    options:
      heading_level: 3
      members:
        - Catalog
        - Format
        - CatalogWarning

## Options and settings

::: xfc_core.schema
    options:
      heading_level: 3
      members:
        - Field
        - Schema

::: xfc_core.config
    options:
      heading_level: 3
      members:
        - MigrateHook
        - load_config
        - needs_migration
        - migrate_in_module
        - save_config
        - set_value
        - reset_value
        - read_stored

::: xfc_core.secrets
    options:
      heading_level: 3

## Manifests

::: xfc_core.manifest
    options:
      heading_level: 3
      members:
        - Manifest
        - FormatDecl
        - ConversionDecl
        - EntrypointDecl
        - ConfigDecl
        - Signature
        - Problem
        - load_manifest
        - validate

## Internal-format transport

::: xfc_core.transport
    options:
      heading_level: 3
      members:
        - Transport
        - FileTransport
        - dump_object
        - get_transport

::: xfc_core.objref
    options:
      heading_level: 3

## Testing

::: xfc_core.testing
    options:
      heading_level: 3
      members:
        - conformance_tests
        - format_conformance_tests
        - find_requirements
        - make_test_root
        - ENV_MODULE_DIRS
