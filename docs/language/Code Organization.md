---
title: Code Organization
---

# Code Organization

> **Status:** Draft convention aligned with the `beam` CLI and `phaser` compiler.

## Source Files

* All Photon source files use the **`.photon`** extension.
* Projects are managed by **`beam`** (and future package manager `replicator`).

## Planned Project Layout

```text
my_project/
├── beam.toml               # Project manifest (TBD)
├── src/
│   ├── main.photon         # Binary entry point
│   └── lib.photon          # Library root
└── tests/
    └── *.photon            # Language & integration tests
```

## Modules & Visibility

* Each `.photon` file or directory forms a module in the package namespace.
* Symbols are private to their module by default and explicitly exported (`pub`).

## Related Pages

* [[contributing/Code Organization|Compiler Source Structure]]
* [[contributing/Testing Strategy|Testing Strategy]]
