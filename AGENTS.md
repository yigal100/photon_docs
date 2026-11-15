# AGENTS.md

## Project: Photon (`beam` / `phaser`)

### 1. Overview & Core Objective

Photon is an experimental systems programming language implemented in Rust.
It implements a traditional compilation pipeline combining Rust-like safety with Zig-style compile-time features.
This workspace contains the source code for the all-in-one CLI tool named `beam` for the language.
`beam` manages all aspects of the build process, including compilation, testing, and packaging.

Notable components (crates) in this workspace:

- The root `photon` crate is the all-in-one CLI tool (`beam`)
- The compiler AKA `phaser`
- TBD: An LSP server
- TBD: Package manager `replicator`
- TBD: Testing framework `holodeck`

The language takes a staged interpretation approach where code is evaluated at multiple phases with capability-based design and first-class Meta-Object Protocol (MOP) and compile-time introspection abilities.

---

### 2. Standards & Repository Conventions

We strictly adhere to open, vendor-neutral standards:

- **Agent Instructions**: This `AGENTS.md` is the primary source of truth for agent behavior and repository rules. Avoid vendor-specific configuration formats unless strictly required.
- **Agent Skills**: Reusable agent capabilities and tools reside in `.agents/skills/` following open skill formats.
- **Task & Tooling Management**: Use `mise` (`.mise/config.toml`) for managing project tasks, tools (`git-cliff`, `markdownlint-cli2`, `adr-tools`, `act`), and local overrides (`.mise/config.local.toml`).
- **Documentation**: All research notes, specifications, architectural decisions, and literature surveys reside in `docs/` following standard GitHub markdown hierarchy.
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
├── LICENSE                 # License terms
├── Cargo.toml              # Rust workspace manifest
├── rust-toolchain.toml     # Rust toolchain pin
├── .gitignore              # Ignores build artifacts, environments, and local overrides
├── .markdownlint-cli2.yaml # Markdownlint configuration
├── .agents/
│   └── skills/             # Standard agent skills and tool definitions
├── .mise/
│   ├── config.toml         # Mise tools and automation tasks
│   ├── config.local.toml.sample
│   └── tasks/              # Mise file-based tasks (e.g. release)
├── .vscode/                # Editor settings, recommendations, and MCP servers
├── .mcp.json               # Root Model Context Protocol (MCP) server configuration
├── compiler/               # Compiler crates (phaser)
├── src/                    # CLI binary (beam)
└── docs/                   # GitHub-convention documentation directory
    ├── README.md           # Documentation index
    ├── architecture/       # System architecture and interface specifications
    └── research/           # Research notes and design explorations
```

---

### 4. Agent Operating Principles

When working in this repository:

1. **High Technical Rigor**: Prioritize direct, mathematically grounded, and technically accurate analysis.
2. **Modular Architecture**: Maintain clean separation of concerns across compiler phases, runtime layers, and tooling.
3. **Reproducibility**: All experiments, build steps, and tests must be reproducible and documented.
4. **Markdown Quality**: Consistently adhere to markdownlint standards on all documentation, specifications, and notes.
5. **Conventional Commits**: Format all git commit messages strictly according to the [Conventional Commits](https://www.conventionalcommits.org/) specification.

## Project nomencluture (first draft)

Word associations:

```mermaid
graph LR
    A[Multiple phases] --> B(Phaser)
    B --> C[Star-Trek]
    C --> D["Beam (short name for CLI tool)"]
    C --> E["Phaser (fast interpreter/compiler)"]
    C --> F["Holodeck (testing/mocking framework?)"]
    C --> G["Replicator (package manager?)"]
```

For consitency and maybe branding we want to keep evocing the same world of ideas.
The above are current tentative first draft and I'm open to suggestions and future revisions the nomencluture.

## Code Conventions for the project

The project is implemented in Rust.

### Naming

We use Rust conventions for naming, e.g.:

- Types: `PascalCase` (e.g., `TokenType`, `AstNode`)
- Functions/variables: `snake_case`
- Constants: `SCREAMING_SNAKE_CASE`

## Development Workflow

### Common Commands

```bash
cargo run <file.photon>      # Compile a Photon file
cargo test               # Run all tests
cargo clippy             # Lint code
cargo fmt                # Format code
cargo check              # Fast compile check
```

### Testing Strategy

- **Unit tests**: `#[cfg(test)]` within each rust module (i.e as close to the souce code as possible, unless the module is too big)
- **Integration tests**: `**/tests/` directory for each crate
- **Language tests**: `/Language_tests/*.photon` files in project root sub-directory
- **Test error cases first** before implementing success paths

## Common Patterns

### Error handing

- `eyre` for a better user experience in Application code (for our cli tools).
- `error-stack` for library code (for better diagnostics)

```rust
// Always propagate errors with ?
fn process_tokens(&mut self) -> PhaserResult<Vec<Token>> {
    let mut tokens = Vec::new();
    while !self.is_at_end() {
        tokens.push(self.scan_token()?); // Use ? operator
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

// Not: pub struct Token { kind: String, ... }
```

## What NOT to Do

❌ **Don't use `.unwrap()` or `.expect()`** in production code
❌ **Don't skip compilation phases** or merge phase logic
❌ **Don't panic** - use `PhaserResult<T>` for all fallible operations
❌ **Don't bypass error handling** - every error needs source position
❌ **Don't create deep module nesting** - keep structure flat (max 2-3 levels)

## Performance Considerations

- **Minimize allocations** in hot paths (lexer, parser)
- **Design for incremental compilation** - structure for caching
- **Profile before optimizing** - measure, don't guess
- **Justify abstractions** - every layer must provide clear value

## Questions to Ask Before Implementing

1. Which compilation phase owns this functionality?
2. What error cases exist? How do we report them with source positions?
3. Does this maintain the zero-dependency policy?
4. Does this respect phase boundaries?
5. How will this be tested (unit + integration)?
6. Is the implementation minimal and focused?

## Additional Resources

- `README.md` - Project overview and setup

---

**Remember**: This is a learning project focused on compiler design fundamentals. Prioritize clarity, correctness, and architectural integrity over premature optimization.
