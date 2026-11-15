---
title: Type System and Contracts
---

# Type System and Contracts

Photon adopts a **rich, nominal static type system**—explicitly rejecting Go-style structural duck-typing and simplistic procedural error handling.

## 1. Nominal Types & Algebraic Data Types (ADTs)

* **Nominal Typing:** Type identity is determined by explicit declaration, not accidental structural shape.
* **Product & Sum Types:** Structs/records and tagged unions (`enum` / sum types) with exhaustive **pattern matching**.
* **Operator Overloading:** Supported through explicit trait/typeclass contracts, providing clean domain expressiveness without custom parser syntax.

## 2. Traits, Typeclasses, and Compile-Time Predicates

* **Traits / Typeclasses:** Define explicit behavioral contracts with associated types and static dispatch (monomorphized or via MOP-controlled dispatch).
* **Unified with First-Class Types:** Traits function both as **static generic constraints** and as **compile-time predicates** over `Type` values during staged evaluation.

## 3. Contracts & Invariants

Photon treats **contracts** as first-class language specifications rather than comments or ad-hoc `assert` macros:

* Function preconditions (`requires`), postconditions (`ensures`), and type invariants can be checked statically (where decidable or at compile time) or lowered to runtime checks in debug/safe modes.

## 4. Error Handling

* **Algebraic Foundation (`Result` / `Option`):** Recoverable errors are modeled explicitly in the type system via `Result<T, E>` and `Option<T>` with ergonomic propagation.
* **Beyond Rust (Open Exploration):** Photon aims to explore error-handling ergonomics beyond Rust's current capabilities—such as structured/checked error sets, error effects, or a limited, well-typed form of exceptions—without sacrificing predictability or type safety.

## Related Pages

* [[Design Principles]]
* [[Metaprogramming Model]]
* [[Memory Safety and Ownership]]
