---
title: Photon Language Archives
---

<!-- markdownlint-disable-next-line MD025 -->
# Photon Central Database

Welcome to the central knowledge repository for the **Photon** (`.photon`) programming language.

## Database Main Index

### Deck 1: Language Protocols

**Target Audience:** Users, Cadets, and Language Designers.
*Essential reading for the Photon language specification.*

* **[[language/index|Core Manual]]**: Primary entry point for the Photon language.
* **[[language/Design Principles|Design Principles]]**: Philosophy, goals, and constraints governing Photon.
* **[[language/Metaprogramming Model|Metaprogramming Model]]**: Multi-phase staging, first-class types, hygienic AST macros, MOP, and annotations.
* **[[language/Memory Safety and Ownership|Memory Safety & Ownership]]**: Hybrid Mutable Value Semantics (MVS), default-borrow / explicit-move, optional lifetimes, and WASM sandboxing.
* **[[language/Type System and Contracts|Type System & Contracts]]**: Nominal ADTs, traits/typeclasses, contracts, and algebraic error handling.
* **[[language/Code Organization|Code Organization]]**: Modules, packages, and `.photon` project layout.
* **[[language/Grammar Specification|Grammar Specification]]**: Draft syntax and grammar sketch.
* **[[language/Language Examples|Language Examples]]**: Illustrative `.photon` design examples.

### Deck 2: Engineering & Internals

**Target Audience:** Compiler Engineers and Contributors.
*Technical specifications for the `phaser` compiler engine and `beam` CLI.*

* **[[contributing/index|Engineering Guide]]**: Entry point for compiler development and workflows.
* **[[architecture/README|Architecture Overview]]**: High-level system architecture index.
* **[[architecture/Compilation Pipeline|Compilation Pipeline]]**: The 5-phase staged compilation pipeline (`phaser`).
* **[[architecture/WASM and Staged Runtime|WASM & Staged Runtime]]**: WASM/WASI Component Model sandbox and runtime target.
* **[[architecture/AST Specification|AST Specification]]**: AST and staged IR requirements.
* **[[contributing/Code Organization|Source Structure]]**: Layout of `beam` (`src/`) and `phaser` (`compiler/`).
* **[[contributing/Testing Strategy|Testing Strategy]]**: Unit, integration, and `.photon` language testing protocols.
* **[[contributing/prime-directive|The Prime Directive]]**: Project charter, open discourse, and technical review standards.

### Deck 3: Research & Explorations

* **[[research/README|Research Index]]**: Literature surveys, type theory, staging, MOP, and MVS references.

---

## Contribution Protocols

**Standard Tool:** **Obsidian** (published via **Quartz**) is the primary format for `docs/`.

When submitting updates to the archives:

1. **Language Design**: Language specification docs reside in `docs/language/`.
2. **Architecture Specs**: Compiler and runtime specs reside in `docs/architecture/`.
3. **Engineering Guides**: Contributor and tooling docs reside in `docs/contributing/`.
4. **Linking**: Maintain the knowledge graph using Obsidian `[[WikiLinks]]`.
5. **Markdown Quality**: Ensure all files pass `mise run lint:md`.

## Mission Status

Status: **Experimental / Design & Early Prototype**

* **Current Objectives:**
  * Finalizing Language Specifications in `docs/language/`.
  * Aligning the `phaser` staged compiler architecture in `docs/architecture/`.
  * Establishing comprehensive tests and `.photon` examples.
