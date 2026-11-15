---
title: Photon Language Manual
---

# Photon Language Manual

**Photon (`.photon`)** is an experimental systems programming language designed to unite **multi-phase metaprogramming** with **Rust-grade memory safety** and a **rich nominal type system**.

## Core Pillars

1. **[[Design Principles]]**: Why Photon exists—combining Zig/Jai/Nemerle/Lisp compile-time power with Rust/Hylo safety and type discipline, explicitly avoiding Go/Jai-style procedural oversimplification.
2. **[[Metaprogramming Model]]**: Multi-phase staging (`stage 0..N` / `comptime`), first-class `Type` and `AST` values, hygienic AST macros for custom control flow (without custom parser syntax), a compile-time Meta-Object Protocol (MOP), and metadata-only annotations.
3. **[[Memory Safety and Ownership]]**: Hybrid Mutable Value Semantics (MVS) and Rust ownership—defaulting to borrow (`let`/`inout` projections) with explicit `move`, full reference lifetimes available when needed, explicit `unsafe`, and WASM-sandboxed comptime execution.
4. **[[Type System and Contracts]]**: Nominal static typing, algebraic data types (ADTs) with pattern matching, traits/typeclasses, contracts, and `Result`/`Option` error handling (with design space for structured error effects or limited, well-typed exceptions).

## Structure & Syntax

* **[[Code Organization]]**: Modules, packages, and `.photon` project layout.
* **[[Grammar Specification]]**: *Draft* lexical and syntactic structure.
* **[[Language Examples]]**: *Illustrative* `.photon` examples demonstrating the core model.
