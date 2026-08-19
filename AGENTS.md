# Agent Guidance (fle-lsp)

## Mission
To provide a high-performance Language Server for Fast Log Entry (FLE) files, enabling features like syntax highlighting, diagnostics, and completions in modern editors.

## Critical Commands
- **Build**: `go build -o fle-lsp ./cmd/main.go`
- **Test**: `go test ./...`
- **Coverage**: `go test -cover ./...`
- **Lint**: `go vet ./...`

## Directory Map
- `root/`: Core library logic (`server.go`, `handlers.go`, `parser.go`, `models.go`).
- `cmd/`: CLI entry point for the server.
- `zed-support/`: Zed extension (Rust/Wasm) and Tree-sitter queries (primary supported editor).
- `tree-sitter-fle/`: Core Tree-sitter grammar implementation.
- `agent_docs/`: Technical deep-dives (Architecture, Editors, Conventions).
- `.github/workflows/`: CI/CD pipelines.

*(Note: `vs-code-support/` was removed to eliminate npm security warnings; focus has transitioned to Zed).*

## Documentation Index
Read these files in `agent_docs/` to understand specific areas:
1. [Architecture](file:///home/loic/projets/fle-lsp/agent_docs/architecture.md): LSP lifecycle and Features.
2. [Editors](file:///home/loic/projets/fle-lsp/agent_docs/editors.md): Setup for Zed, Helix, Neovim, and legacy VS Code note.
3. [Testing Guidelines](file:///home/loic/projets/fle-lsp/agent_docs/testing_guidelines.md): CI/CD, coverage thresholds, and golden-file tests.
4. [Conventions](file:///home/loic/projets/fle-lsp/agent_docs/conventions.md): Code style, domain models, and **Line Normalization**.
5. [Publishing](file:///home/loic/projets/fle-lsp/agent_docs/publishing.md): Publishing documentation and notes on legacy VS Code packaging.

## Linter Guidelines
- We use **golangci-lint v2**.
- Configuration is in `.golangci.yml` (requires `version: "2"`).
- **Mandatory**: Always run `make lint` and ensure it passes before building your walkthrough or finalizing a task.

> [!IMPORTANT]
> Always run the build/test commands before finishing a task to ensure the server remains functional.
