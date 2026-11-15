# AGENTS.md

## Project: Photon (`beam` / `phaser`)

### 1. Overview & Core Objective

Photon is an experimental systems programming language implemented in Rust.
It combines:

- **A multi-phase compile-time model**: First-class types as values, staged compilation (`stage 0..N` / `comptime`), hygienic AST macros (for custom control flow without custom parser syntax), and a compile-time Meta-Object Protocol (MOP).
- **Rust-level memory safety with Mutable Value Semantics (MVS)**: Defaulting to borrow (`let` / `inout` projections) with explicit `move` semantics, full Rust-style reference lifetimes available when needed, and explicit `unsafe` escape hatches.
- **A rich nominal type system**: Algebraic data types (ADTs), pattern matching, traits/typeclasses, contracts, and `Result`/`Option` error handling (with room to explore structured error effects or limited, well-typed exceptions).
- **WASM/WASI-first staged execution**: `phaser` uses a staged interpreter and the WASM/WASI Component Model for both sandboxed compile-time evaluation and portable runtime output, with native machine code (LLVM/Cranelift) planned as a future backend.

This workspace contains the source code for the all-in-one CLI tool named `beam` (`src/`) and the `phaser` compiler (`compiler/`).

Notable components (crates) in this workspace:

- The root `beam` crate (`src/`) is the all-in-one CLI tool
- The `compiler` crate (`compiler/`) implements the `phaser` compiler (prototype)
- TBD: An LSP server
- TBD: Package manager `replicator`
- TBD: Testing framework `holodeck`

---

### 2. Standards & Repository Conventions

We strictly adhere to open, vendor-neutral standards:

- **Agent Instructions**: This `AGENTS.md` is the primary source of truth for agent behavior and repository rules. Avoid vendor-specific configuration formats unless strictly required.
- **Task & Tooling Management**: Use `mise` (`.mise/config.toml`) for managing project tasks, tools (`git-cliff`, `markdownlint-cli2`, `adr-tools`, `act`), and local overrides (`.mise/config.local.toml`).
- **Documentation**: All specifications, language design docs, architectural decisions, and research notes reside in `docs/` using **Obsidian-flavored Markdown** (`[[WikiLinks]]`) for Quartz publishing (`quartz.config.yaml`), while adhering to `.markdownlint-cli2.yaml`.
- **Markdown Standards**: Strictly adhere to standard markdownlint rules across all documentation and markdown files (blank lines surrounding headings, lists, and code fences; explicit language tags on fenced code blocks; no trailing spaces; single trailing newline).
- **Commit Messages**: Strictly follow the [Conventional Commits](https://www.conventionalcommits.org/) specification (`<type>[optional scope]: <description>`) for all git commit messages (e.g., `feat`, `fix`, `docs`, `refactor`, `test`, `chore`).

---

### 3. Repository Structure

```text
photon/
├── AGENTS.md               # Agent guidelines, project context, and constraints
├── README.md               # Project overview and getting started
├── CONTRIBUTING.md         # Contribution guidelines and engineering standards
├── CHANGELOG.md            # Generated changelog
├── cliff.toml              # Conventional commit & changelog configuration
├── quartz.config.yaml      # Quartz static site configuration for docs/
├── LICENSE                 # License terms
├── Cargo.toml              # Rust workspace manifest (beam CLI)
├── rust-toolchain.toml     # Rust toolchain pin
├── .gitignore              # Ignores build artifacts, environments, and local overrides
├── .markdownlint-cli2.yaml # Markdownlint configuration
├── .mise/
│   └── config.toml         # Mise tools and automation tasks
├── compiler/               # Compiler crate (phaser)
├── src/                    # CLI binary (beam)
├── research/               # Reference PDFs and literature
└── docs/                   # Obsidian/Quartz documentation directory
    ├── index.md            # Quartz/Obsidian central hub
    ├── README.md           # Documentation directory overview
    ├── language/           # Language specifications and design docs
    ├── architecture/       # System architecture and compiler pipeline specs
    ├── contributing/       # Engineering guides, charter, and testing strategy
    └── research/           # Research notes and literature surveys
```

---

### 4. Agent Operating Principles

When working in this repository:

1. **High Technical Rigor**: Prioritize direct, mathematically grounded, and technically accurate analysis.
2. **Modular Architecture**: Maintain clean separation of concerns across compiler phases, runtime layers, and tooling.
3. **Reproducibility**: All experiments, build steps, and tests must be reproducible and documented.
4. **Markdown Quality**: Consistently adhere to markdownlint standards on all documentation, specifications, and notes.
5. **Conventional Commits**: Format all git commit messages strictly according to the [Conventional Commits](https://www.conventionalcommits.org/) specification.
6. **Consistent Branding & Messaging**: Maintain cohesive **Star-Trek / space-exploration** naming and phrasing across all docs, CLI output, and tooling (`beam`, `phaser`, `holodeck`, `replicator`, and [The Prime Directive](docs/contributing/prime-directive.md)). Avoid leftover legacy branding (such as `Iron`) or conflicting terminology.

## Project Nomenclature

```mermaid
graph LR
    A[Multiple phases] --> B(Phaser)
    B --> C[Star-Trek]
    C --> D["Beam (all-in-one CLI tool)"]
    C --> E["Phaser (staged interpreter and compiler)"]
    C --> F["Holodeck (testing/mocking framework, TBD)"]
    C --> G["Replicator (package manager, TBD)"]
```

## Code Conventions for the Project

The project is implemented in Rust.

### Naming

We use Rust conventions for naming, e.g.:

- Types: `PascalCase` (e.g., `TokenType`, `AstNode`)
- Functions/variables: `snake_case`
- Constants: `SCREAMING_SNAKE_CASE`

## Development Workflow

### Common Commands

```bash
cargo run -- <args>      # Run the beam CLI
cargo test --workspace   # Run all tests
cargo clippy --workspace # Lint code
cargo fmt --all          # Format code
cargo check --workspace  # Fast compile check
mise run lint:md         # Lint all markdown files
```

### Testing Strategy

- **Unit tests**: `#[cfg(test)]` within each Rust module (as close to the source code as possible, unless the module is too big)
- **Integration tests**: `**/tests/` directory for each crate
- **Language tests**: `Language_tests/*.photon` files for `.photon` language test cases (planned)
- **Test error cases first** before implementing success paths

## Common Patterns

### Error Handling

- `eyre` for user-facing error reporting in CLI/application code (`beam`).
- `error-stack` for structured diagnostics with source spans in library/compiler code (`phaser`).

```rust
// Always propagate errors with ?
fn process_tokens(&mut self) -> PhaserResult<Vec<Token>> {
    let mut tokens = Vec::new();
    while !self.is_at_end() {
        tokens.push(self.scan_token()?);
    }
    Ok(tokens)
}
```

#### Error Type Conversion

```rust
// Implement From traits for seamless conversion
impl From<LexerError> for PhaserError {
    fn from(err: LexerError) -> Self {
        PhaserError::Lexer(err)
    }
}
```

### Enum-Based Design

```rust
// Prefer enums over booleans or strings
pub enum TokenType {
    Identifier,
    Number,
    String,
    // ... variants
}
```

## What NOT to Do

- **Don't use `.unwrap()` or `.expect()`** in production code
- **Don't skip compilation phases** or merge phase logic
- **Don't panic** — use `PhaserResult<T>` for all fallible operations
- **Don't bypass error handling** — every error needs a source position
- **Don't create deep module nesting** — keep structure flat (max 2–3 levels)

## Questions to Ask Before Implementing

1. Which compilation phase owns this functionality?
2. What error cases exist? How do we report them with source positions?
3. Are any new crate dependencies strictly justified and minimal?
4. Does this respect phase boundaries and staged execution invariants?
5. How will this be tested (unit + integration + `.photon` tests)?
6. Is the implementation minimal and focused?

## Additional Resources

- `README.md` — Project overview and setup
- `docs/index.md` — Central documentation hub

---

**Remember**: This is a learning and research-driven systems language project. Prioritize clarity, correctness, and architectural integrity over premature optimization.
