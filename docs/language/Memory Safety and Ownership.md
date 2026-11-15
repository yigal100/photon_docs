---
title: Memory Safety and Ownership
---

# Memory Safety and Ownership

Photon combines **Rust-grade memory safety** with **Mutable Value Semantics (MVS)** inspired by Hylo, aiming for zero-cost static safety without forcing lifetime annotations into everyday code.

## 1. Hybrid MVS + Ownership Model

### Default to Borrow, Mark Move

In contrast to Rust (where assignment/passing moves by default and borrowing is marked with `&` / `&mut`):

* **Borrow by Default (MVS):** Function parameters and local access default to scoped **borrow projections**—immutable (`let`) or exclusive mutable (`inout`)—checked statically without requiring explicit lifetime parameters (`'a`).
* **Explicit Move:** Transferring ownership out of a binding is **explicitly marked** (`move`), making ownership transfers visible at the call site and eliminating accidental moves.

### Full Reference Lifetimes When Needed

While MVS handles the majority of systems code cleanly, Photon **does not rule out** Rust-style explicit reference lifetimes:

* First-class references with explicit lifetimes remain available for zero-copy views, self-referential/intrusive patterns, and low-level data structures where second-class projections are insufficient.

## 2. Explicit `unsafe` Boundaries

Low-level systems programming (raw pointers, FFI, custom allocators, hardware/MMIO access) is supported inside explicit `unsafe` blocks or functions, keeping safety invariants auditable and localized.

## 3. WASM-Sandboxed Compile-Time Execution

Compile-time stages (`comptime` / `stage 1..N`) execute inside a **WASM/WASI sandboxed environment**:

* Arbitrary compile-time code (including third-party macros and MOP hooks) cannot silently access the host filesystem, network, or arbitrary memory without explicit WASI capability grants.
* Memory safety at compile time is enforced by both the Photon type/ownership checker and the WASM sandbox boundary.

## Related Pages

* [[Design Principles]]
* [[Metaprogramming Model]]
* [[architecture/WASM and Staged Runtime|WASM & Staged Runtime]]
