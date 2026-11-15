# Photon Programming Language

**Photon (`.photon`)** is an experimental systems programming language combining a **multi-phase metaprogramming model** (first-class types, staged evaluation, hygienic AST macros, and a compile-time Meta-Object Protocol) with **Rust-level memory safety** (defaulting to Mutable Value Semantics with explicit moves and full reference lifetimes when needed) and a **rich nominal type system**.

The workspace contains the all-in-one CLI tool **`beam`** (`src/`) and the **`phaser`** compiler (`compiler/`), targeting a **WASM/WASI Component Model** sandbox and runtime with native machine code planned as a future backend.

## Documentation

All project documentation is maintained in [`docs/`](./docs/) using Obsidian-flavored Markdown (published via Quartz).

Visit the [Documentation Home](./docs/index.md) (or [`docs/README.md`](./docs/README.md)) for:

* **[Language Documentation](./docs/language/index.md)**: Design principles, multi-phase metaprogramming & MOP, memory safety (MVS + ownership), type system, and examples.
* **[Architecture & Specifications](./docs/architecture/README.md)**: The `phaser` staged compilation pipeline, WASM/WASI runtime, and AST/IR specs.
* **[Contributing Guide](./docs/contributing/index.md)**: Engineering workflows, compiler code organization, testing strategy, and project charter.
* **[Research](./docs/research/README.md)**: Background research and literature surveys.

## Project Status

Status: **Experimental / Design & Early Prototype**

Photon is currently in active language design and early compiler prototyping. The documentation in `docs/` serves as the authoritative specification informing upcoming implementation stages.

## Contributing

We welcome contributions! Please see the [Contributing Guide](./CONTRIBUTING.md) and [`docs/contributing/index.md`](./docs/contributing/index.md) for details on how to get started.
