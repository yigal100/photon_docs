---
title: Design Principles
---

# Design Principles

Photon is built around a deliberate tension: **maximum compile-time expressiveness** paired with **strict static safety and type discipline**.

## 1. Compile-Time Power Without Losing Discipline

Languages like **Zig** and **Jai** demonstrate the power of running the language itself at compile time with first-class types, while **Lisp** and **Nemerle** demonstrate the power of syntactic/AST macros and **CLOS** demonstrates the power of a **Meta-Object Protocol (MOP)**.

However, Photon explicitly rejects the **overly simplistic proceduralism** that Jai inherits from Go (such as structural duck-typing, minimal type abstraction, and ad-hoc error handling). Instead, Photon pairs its staged metaprogramming engine with:

* **Rust-level memory safety** (hybrid MVS + ownership/lifetimes).
* **A rich nominal type system** (ADTs, traits/typeclasses, and explicit contracts).

## 2. Explicit Multi-Phase Staging

Compilation is not a black box or a single rigid pass. Photon models compilation as **explicitly staged evaluation** (`stage 0..N` / `comptime`):

* Code at earlier stages executes inside a **WASM-sandboxed environment** during compilation.
* Types (`Type`) and hygienic syntax fragments (`AST`/`Expr`) are first-class values at compile time.
* Metaprogramming stays within Photon's unified grammar—there are **no arbitrary reader/parser macros**—while in-language constructs (operator overloading, hygienic AST macros, and MOP hooks) provide full expressiveness, including custom control flow such as `async`/`await`.

## 3. Ergonomic Memory Safety (MVS + Ownership)

Memory safety should not require fighting lifetime annotations in everyday code:

* **Default to Borrow (MVS):** Function parameters and local projections default to Mutable Value Semantics (`let` / `inout` borrows), eliminating lifetime noise in the common case.
* **Explicit Move:** Ownership transfer (`move`) is explicitly marked rather than implicit.
* **Full Lifetimes When Needed:** Rust-style explicit reference lifetimes remain available for zero-copy views, intrusive structures, and low-level systems patterns.
* **Explicit `unsafe`:** Low-level hardware/FFI operations are isolated behind explicit `unsafe` boundaries.

## 4. Nominal Types, Contracts, and Honest Semantics

* **Nominal over Structural:** Types, traits, and interfaces are nominal and explicitly declared.
* **Proper Contracts:** Preconditions, postconditions, and trait/typeclass constraints are first-class citizens, not afterthoughts.
* **Annotations Are Metadata Only:** Annotations (e.g., `@likely`, `@unlikely`, `@inline`) convey optimization hints, ABI/layout metadata, or diagnostics—never hidden semantic rewrites that substitute for proper language constructs.

## Related Pages

* [[Metaprogramming Model]]
* [[Memory Safety and Ownership]]
* [[Type System and Contracts]]
* [[architecture/Compilation Pipeline|Compilation Pipeline]]
