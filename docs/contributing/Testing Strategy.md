---
title: Testing Strategy
---

# Testing Strategy

Photon follows an **error-first** testing discipline across all compiler phases and CLI commands.

## Test Layers

1. **Unit Tests (`#[cfg(test)]`)**: Co-located inside each Rust module (`lexer`, `parser`, `analysis`, `comptime`, `codegen`) to verify isolated invariants and error reporting with source spans.
2. **Integration Tests (`tests/`)**: End-to-end Rust integration tests for `phaser` compilation and `beam` CLI workflows.
3. **Language Tests (`Language_tests/*.photon`)**: `.photon` programs testing staged evaluation, first-class types, hygienic macros, MOP hooks, MVS borrowing/moving, and WASM execution (planned).

## Guidelines

* **Test error cases first** before implementing success paths.
* Every compiler error test must verify accurate source span reporting (`error-stack` diagnostics).
* Run the full suite via `mise run test` (or `cargo test --workspace`).

## Related Pages

* [[index|Engineering Guide]]
* [[Code Organization]]
