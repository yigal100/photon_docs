---
title: Grammar Specification
---

# Grammar Specification

> **Status:** Early Design Sketch — Subject to refinement as `phaser` (Phase 2 parser) is implemented.

## 1. Lexical & Syntactic Philosophy

Photon maintains a **fixed, unambiguous surface grammar**:

* No arbitrary reader macros or user-defined parser extensions.
* Expressiveness comes from first-class `Type` values, operator overloading, hygienic AST macros, and MOP hooks.

## 2. Core Syntactic Forms (Sketch)

| Construct | Purpose | Notes |
| --- | --- | --- |
| `fn` | Function declaration | Parameters default to borrow (`let` / `inout`); `move` is explicit |
| `struct` / `enum` | Nominal product & sum types | Exhaustive `match` for ADTs |
| `trait` / `impl` | Typeclass contracts & implementations | Static constraints and comptime predicates |
| `comptime` / `stage` | Staged compile-time evaluation | Evaluates in WASM sandbox |
| `macro` | Hygienic AST transformation | Operates within fixed surface syntax |
| `unsafe` | Unchecked low-level boundary | Isolates raw pointers / FFI |
| `@name(...)` | Metadata & optimization annotations | Hints only (e.g., `@likely`, `@inline`), never semantic crutches |

## 3. Related Pages

* [[Metaprogramming Model]]
* [[Language Examples]]
* [[architecture/AST Specification|AST Specification]]
