---
title: Metaprogramming Model
---

# Metaprogramming Model

Photon's compile-time model unifies **multi-phase staged compilation**, **first-class types**, **hygienic AST macros**, and a **compile-time Meta-Object Protocol (MOP)**—while keeping a single, predictable surface syntax.

## 1. Multi-Phase Staged Compilation

Unlike single-pass `comptime`, Photon supports **arbitrary compilation stages** (`stage 0..N`):

* **Stage 0 (Runtime):** The final executable artifact (e.g., WASM/WASI component or future native binary).
* **Stage 1..N (Compile Time):** Earlier stages execute during compilation inside a deterministic, **WASM-based sandboxed environment** (see [[architecture/WASM and Staged Runtime|WASM & Staged Runtime]]).
* Code in stage $k$ can inspect, compute, and emit code or types for stage $k - 1$.

## 2. First-Class Types (`Type`)

At compile time, types are **first-class values** of type `Type`:

* Functions can accept and return `Type` values (enabling type-level computation, generic data structures, and schema-driven generation without a separate template sub-language).
* Types can be introspected (fields, variants, sizes, alignments, trait implementations) and synthesized programmatically at compile time.

## 3. Hygienic AST Macros (No Custom Parser Syntax)

Inspired by **Nemerle** and **Lisp** macros, Photon supports **hygienic AST/expression macros** via quotation and splicing:

* **In-Scope Expressiveness:** Macros can implement custom control-flow abstractions (such as `async`/`await`, resource scopes, or pattern-matching DSLs) by transforming `AST`/`Expr` values.
* **Fixed Surface Grammar:** Photon deliberately **does not** allow arbitrary custom syntax or reader macros that alter the lexer/parser. Expressiveness comes from standard Photon syntax, operator overloading, and hygienic macros—preserving reliable IDE/LSP tooling, formatting, and error diagnostics.
* **Hygiene:** Macro-generated bindings are lexically hygienic by default to prevent accidental variable capture.

## 4. Compile-Time Meta-Object Protocol (MOP)

Photon includes a **compile-time MOP** that exposes hooks into how declarations and semantics are constructed:

* **Type & Declaration Hooks:** Customize how structs, ADTs, fields, and trait implementations are synthesized, validated, or lowered at compile time.
* **Dispatch & Layout Customization:** Intercept method/trait dispatch or memory layout generation cleanly through typed meta-objects rather than ad-hoc string concatenation.
* **Zero Runtime Overhead:** Because the MOP operates during staged compilation, its abstractions resolve before runtime code generation.

## 5. Annotations: Metadata Only

Annotations in Photon (e.g., `@likely`, `@unlikely`, `@inline`) are strictly for **metadata and compiler/optimizer hints**:

* Annotations **must not** be used as a crutch to replace proper language semantics (avoiding "magic attribute" programming where behavior is hidden behind decorators).
* Semantic transformations belong in explicit language constructs, hygienic macros, or MOP hooks—never disguised as passive annotations.

## Related Pages

* [[Design Principles]]
* [[Type System and Contracts]]
* [[architecture/Compilation Pipeline|Compilation Pipeline]]
* [[architecture/AST Specification|AST Specification]]
