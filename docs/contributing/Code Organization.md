---
title: Compiler & CLI Code Organization
---

# Compiler & CLI Code Organization

The Photon workspace is split into two primary Rust crates:

* **`beam` (`src/`)**: The all-in-one CLI tool (`build`, `run`, `completion`, etc.).
* **`phaser` (`compiler/`)**: The staged interpreter and compiler crate (currently named `compiler` in `Cargo.toml`).

## Current Prototype vs. Target Structure

The existing `compiler/src/` contains an early prototype (`ast.rs`, `semantic.rs`, `lib.rs`, `backend/eval.rs`, `backend/wasm.rs`). As the design in [[architecture/Compilation Pipeline|Compilation Pipeline]] is implemented, `compiler/` (`phaser`) will be organized into the 5-phase pipeline:

```text
compiler/ (phaser)
├── src/
│   ├── lib.rs              # Main exports, PhaserResult definition
│   ├── lexer/              # Phase 1: Tokenization
│   ├── parser/             # Phase 2: Hygienic AST construction
│   ├── analysis/           # Phase 3: Nominal types, contracts & MVS/borrow checking
│   ├── comptime/           # Phase 4: Staged evaluation, macros & MOP (WASM sandbox)
│   └── codegen/            # Phase 5: WASM/WASI Component Model (and future native)
├── tests/                  # Integration tests
├── samples/                # Example .photon files
└── Cargo.toml
```

## Related Pages

* [[index|Engineering Guide]]
* [[architecture/Compilation Pipeline|Compilation Pipeline]]
* [[Testing Strategy]]
