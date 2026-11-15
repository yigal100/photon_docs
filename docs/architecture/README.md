---
title: Architecture & Specifications
---

# Architecture & Specifications

This directory holds architectural blueprints, compiler pipeline specifications, and runtime designs for **`phaser`** (located in `compiler/`).

## Documents

* **[[Compilation Pipeline]]**: The 5-phase staged compilation pipeline (`lexer` → `parser` → `analysis` → `comptime`/MOP → `codegen`).
* **[[WASM and Staged Runtime]]**: How the WASM/WASI Component Model powers both sandboxed compile-time staging and portable runtime output (with native machine code as a future backend).
* **[[AST Specification]]**: Abstract Syntax Tree and staged IR requirements (spans, hygiene, stage annotations, and first-class `Type`/`AST` values).
