# Extension Publishing & Bundling

> [!NOTE]
> **VS Code Extension Deprecation & Removal**:
> The VS Code extension (`vs-code-support/`) and its associated release workflow (`.github/workflows/extension-release.yml`) have been removed from this repository to address npm dependency security vulnerabilities and focus development on the Zed editor.

## Historical Bundling Strategy (Legacy VS Code)

Historically, the project used a zero-configuration bundling strategy for VS Code to simplify user installation without requiring Go to be installed:
- Cross-compiled `fle-lsp` binaries were placed in `vs-code-support/bin/`.
- The Node.js client dynamically detected the operating system and launched the platform binary.
- Multi-platform `.vsix` packages were generated for `linux-x64`, `win32-x64`, `darwin-x64`, and `darwin-arm64`.

## Zed Distribution

The project now focuses on Zed support located in `zed-support/`. Zed uses a native WebAssembly/Rust extension combined with Tree-sitter and directly invokes the `fle-lsp` binary.

