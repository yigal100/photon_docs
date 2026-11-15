---
title: Compilation Pipeline
---

# `phaser` Compilation Pipeline

> **Current Prototype Note:** The existing `compiler/src/` directory (`ast.rs`, `semantic.rs`, `backend/eval.rs`, `backend/wasm.rs`) is an early prototype. The 5-phase staged architecture below is the target design.

## High-Level Pipeline

`phaser` is structured as a **5-phase staged compiler** where compile-time evaluation, hygienic macro expansion, and Meta-Object Protocol (MOP) hooks execute inside a **WASM/WASI sandbox**.

```mermaid
graph LR
    A["Source (.photon)"] --> B["Phase 1: Lexer"]
    B --> C["Phase 2: Parser"]
    C --> D["Phase 3: Semantic, Type & MVS/Borrow Analysis"]
    D --> E["Phase 4: Staged Comptime, Macros & MOP (WASM Sandbox)"]
    E --> F["Staged IR"]
    F --> G["Phase 5: Codegen (WASM/WASI Component Model)"]
    G --> H["Native Machine Code (Future: LLVM/Cranelift)"]
```

## Phase Responsibilities

1. **Phase 1 — Lexical Analysis (`lexer/`)**: Tokenizes `.photon` source into tokens with accurate source spans (`Span`). No custom reader macros.
2. **Phase 2 — Syntax Analysis (`parser/`)**: Builds the hygienic AST with fixed surface grammar, preserving stage markers (`comptime`/`stage`) and metadata annotations (`@attr`).
3. **Phase 3 — Semantic, Type & Ownership Analysis (`analysis/`)**:
   * Nominal name resolution and ADT/trait typechecking.
   * Contract (`requires`/`ensures`) validation.
   * Hybrid MVS (default-borrow `let`/`inout` + explicit `move`) and optional explicit lifetime checking.
4. **Phase 4 — Staged Comptime, Macros & MOP (`comptime/`)**:
   * Evaluates `stage N` / `comptime` code in the WASM sandbox.
   * Resolves first-class `Type` values, expands hygienic AST macros, and runs MOP declaration/dispatch hooks.
   * Feeds generated AST/types back through analysis until Stage 0 (runtime) is fully lowered.
5. **Phase 5 — Code Generation (`codegen/`)**:
   * Emits **WASM/WASI Component Model** modules as the primary target.
   * Native machine code (LLVM/Cranelift) is planned as a future backend.

## Related Pages

* [[WASM and Staged Runtime]]
* [[AST Specification]]
* [[language/Metaprogramming Model|Metaprogramming Model]]
* [[contributing/Code Organization|Compiler Code Organization]]
