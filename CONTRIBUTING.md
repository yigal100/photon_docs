# Contributing to Photon

Thank you for your interest in contributing to **Photon**.

---

## Guiding Principles

When contributing to this repository, keep the following core principles in mind:

- **High Technical Rigor**: Prioritize reproducible, well-tested, and transparent designs.
- **Vendor-Neutral & Open Standards**: We use open formats across all tools and agent interfaces. Keep agent instructions in `AGENTS.md`, reusable agent skills in `.agents/skills/`, and documentation in `docs/` (using Obsidian-flavored Markdown for Quartz publishing).
- **Phased Development**: Follow disciplined progression from design and specification to prototype and implementation.
- **The Prime Directive**: See [`docs/contributing/prime-directive.md`](docs/contributing/prime-directive.md) for the project's charter, open discourse principles, and technical collaboration standards.

---

## Development Environment

We use [`mise`](https://mise.jdx.dev/) for deterministic toolchain, runtime, and task management, alongside [`rust-toolchain.toml`](rust-toolchain.toml) for the Rust compiler.

### Prerequisites

Ensure you have `mise` installed on your machine. Refer to the [mise installation guide](https://mise.jdx.dev/getting-started.html) for platform-specific installation instructions.

### Shell Activation (Recommended)

For the best local development experience, activate `mise` in your shell:

```bash
# For zsh:
eval "$(mise activate zsh)"

# For bash:
eval "$(mise activate bash)"
```

### Toolchain Installation

Install all tools declared in [`.mise/config.toml`](.mise/config.toml):

```bash
mise install
```

### Local Configuration & Overrides

If you need custom toolchain versions, local environment variables, or developer-specific settings without dirtying the git working tree, copy the local template:

```bash
cp .mise/config.local.toml.sample .mise/config.local.toml
```

All `*.local.toml` and `.mise/*.local.toml` files are excluded in [`.gitignore`](.gitignore).

### Task Automation

The repository configures common automation tasks inside [`.mise/config.toml`](.mise/config.toml). Inspect all available tasks using:

```bash
mise tasks
```

Common tasks:

```bash
mise run check             # Check Rust workspace compilation
mise run build             # Build Rust workspace
mise run test              # Run Rust workspace tests
mise run lint              # Lint Rust code with clippy
mise run lint:md           # Lint markdown files with markdownlint-cli2
mise run fmt               # Format Rust code with rustfmt
mise run changelog         # Generate CHANGELOG.md from Conventional Commits
mise run changelog:preview # Preview unreleased changelog
mise run release:dry-run   # Preview next version bump and notes
mise run release           # Cut a new release commit and git tag
```

---

## Quality and Standards

- **Conventional Commits**: Format all commit messages strictly according to the [Conventional Commits](https://www.conventionalcommits.org/) specification (`<type>[optional scope]: <description>`).
- **Markdown Standards**: Adhere to clean markdownlint standards (`.markdownlint-cli2.yaml`) across all documents and notes, and use Obsidian `[[WikiLinks]]` inside `docs/`.
- **Engineering Docs**: See [`docs/contributing/index.md`](docs/contributing/index.md) for compiler internals, code organization, and testing strategy.
