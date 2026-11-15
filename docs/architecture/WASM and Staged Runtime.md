---
title: WASM and Staged Runtime
---

# WASM and Staged Runtime

Photon uses **WebAssembly (WASM) and the WASI Component Model** in two complementary roles:

1. **Compile-Time Sandboxed Execution (Staged Interpreter):**
   * All `comptime` and `stage 1..N` code—including user-written type generators, hygienic AST macros, and MOP hooks—runs inside an isolated WASM sandbox.
   * This prevents untrusted or third-party build-time code from accessing host files, environment variables, or network sockets unless explicitly granted via WASI capabilities.
   * Ensures deterministic, reproducible staged compilation across machines.

2. **Primary Runtime Compilation Target:**
   * Stage 0 (runtime) code lowers to **WASM/WASI Component Model** artifacts.
   * Native machine code generation (via LLVM or Cranelift) is planned as a **future backend** once the staged IR and WASM/WASI target are mature.

## Related Pages

* [[Compilation Pipeline]]
* [[language/Memory Safety and Ownership|Memory Safety & Ownership]]
* [[language/Metaprogramming Model|Metaprogramming Model]]
