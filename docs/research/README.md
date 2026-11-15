---
title: Research & Explorations
---

# Research & Explorations

This directory holds background research notes, literature surveys, and design explorations informing **Photon**.

> **Reference Literature:** Core PDFs (`typesystems.pdf`, `category-theory-for-programmers.pdf`) are stored in the top-level `research/` directory.

## Key Research Areas

1. **Staged Compilation & Metaprogramming**:
   * Zig `comptime` and Jai compile-time execution (first-class types as values).
   * Nemerle & Lisp hygienic AST macros (custom control flow within fixed syntax).
   * CLOS Meta-Object Protocol (MOP) adapted to static, compile-time type/declaration construction.
2. **Memory Safety & Value Semantics**:
   * Hylo (Mutable Value Semantics, `let`/`inout` projections, default-borrow).
   * Rust ownership, explicit `move`, and reference lifetimes.
   * WASM/WASI Component Model sandboxing for deterministic compile-time execution.
3. **Type Systems, Contracts & Error Handling**:
   * Nominal ADTs, traits/typeclasses, and design-by-contract (`requires`/`ensures`).
   * Exploring error-handling models beyond Rust (structured error effects and limited, well-typed exceptions).

## Related Pages

* [[language/Design Principles|Design Principles]]
* [[language/Metaprogramming Model|Metaprogramming Model]]
* [[language/Memory Safety and Ownership|Memory Safety & Ownership]]
* [[language/Type System and Contracts|Type System & Contracts]]
