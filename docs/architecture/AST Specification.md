---
title: AST Specification
---

# AST Specification

> **Status:** Target Design Requirements (informing the evolution of `compiler/src/ast.rs`).

## Core Requirements

Every AST node in `phaser` must carry:

1. **Source Span (`Span`)**: Exact file, byte/line/column range for `error-stack` diagnostics.
2. **Hygiene Context**: Lexical scope / macro-expansion hygiene marks so hygienic AST macros never suffer accidental variable capture.
3. **Stage Marker**: Indicates whether an expression or declaration belongs to runtime (`Stage(0)`) or a compile-time stage (`Stage(n)`).
4. **Metadata Annotations**: Attached `@name(...)` hints (e.g., `@likely`, `@inline`), kept distinct from semantic AST nodes.

## First-Class `Type` and `AST` Representations

* `Type` values at compile time map to canonical type descriptors in `analysis/` and `comptime/`, enabling introspection and programmatic synthesis.
* `AST` / `Expr` quotation nodes represent typed or untyped syntax fragments passed across compilation stages.

## Related Pages

* [[Compilation Pipeline]]
* [[language/Metaprogramming Model|Metaprogramming Model]]
* [[language/Grammar Specification|Grammar Specification]]
