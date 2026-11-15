# Staged Interpreter & Compiler (`phaser`)

> **Note:** The compiler crate currently lives in `compiler/` in the workspace (`Cargo.toml`). The existing files in `compiler/src/` (`ast.rs`, `semantic.rs`, `backend/eval.rs`, `backend/wasm.rs`) are an early prototype; see `docs/architecture/` for the full target specification.

## High-Level Architecture

Photon uses a **5-phase staged compilation pipeline** where the compiler acts as a staged interpreter (`stage 0..N` / `comptime`) backed by a **WASM/WASI Component Model** sandbox, producing portable WASM/WASI components (with native machine code via LLVM/Cranelift planned as a future backend).

```mermaid
graph LR
    A["Source Code (.photon)"] --> B(Lexical Analysis)
    B --> C{Syntax Analysis}
    C --> D["Abstract Syntax Tree (AST)"]
    D --> E("Semantic, Type & MVS/Ownership Analysis")
    E --> F("Staged Comptime, Macros & MOP Evaluation (WASM Sandbox)")
    F --> G{"Intermediate Representation (IR)"}
    G --> H("Code Generation (WASM/WASI Component Model)")
    H --> I["Native Machine Code (Future)"]
```

## Interpreter vs. Compiler Modes

The compiler *is* a staged interpreter: compile-time stages evaluate Photon code inside a WASM-based sandboxed environment (manipulating first-class `Type` values, hygienic AST macros, and MOP hooks), while runtime stages are lowered and emitted as WASM/WASI components.

## Target File Structure Reference

```text
compiler/ (phaser)
├── src/
│   ├── lib.rs              # Main exports, PhaserResult definition
│   ├── lexer/              # Phase 1: Tokenization
│   ├── parser/             # Phase 2: AST construction
│   ├── analysis/           # Phase 3: Semantic, type, contract, and MVS/borrow analysis
│   ├── comptime/           # Phase 4: Staged evaluation, hygienic macros, and MOP
│   └── codegen/            # Phase 5: WASM/WASI (and future native) code generation
├── tests/                  # Integration tests
├── samples/                # Example .photon files
└── Cargo.toml
```
