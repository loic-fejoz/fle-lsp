# Editor Integration Guide

This document outlines the setup and configuration for various editors supporting `fle-lsp`.

## 1. Zed
The Zed extension is a hybrid solution providing both Tree-sitter highlighting and LSP services.

### Installation
- Build the LSP: `go build -o fle-lsp ./cmd/main.go`
- Install the extension as a "Dev Extension" by dragging the `zed-support` folder into Zed.

### Configuration
Update your `settings.json`:
```json
{
  "lsp": {
    "fle": {
      "binary": { "path": "/path/to/fle-lsp" }
    }
  }
}
```

## 2. Helix (`hx`)
Helix uses Tree-sitter for highlighting and `languages.toml` for LSP.

### Configuration
Add to `~/.config/helix/languages.toml`:
```toml
[[language]]
name = "fle"
scope = "source.fle"
file-types = ["fle"]
language-servers = [ "fle-lsp" ]

[language-server.fle-lsp]
command = "fle-lsp"
```

### Queries
Copy `zed-support/languages/fle/highlights.scm` to your Helix runtime:
`cp zed-support/languages/fle/highlights.scm ~/.config/helix/runtime/queries/fle/highlights.scm`

## 3. Neovim
Use the built-in LSP client.

### Setup
```lua
vim.filetype.add({ extension = { fle = "fle" } })
vim.api.nvim_create_autocmd("FileType", {
  pattern = "fle",
  callback = function()
    vim.lsp.start({
      name = "fle-lsp",
      cmd = { "fle-lsp" },
      root_dir = vim.fn.getcwd(),
    })
  end,
})
```

## 4. VS Code (Deprecated / Removed)

> [!NOTE]
> The dedicated VS Code extension (`vs-code-support/`) has been removed from this repository due to npm dependency maintenance overhead and security warnings on GitHub.
>
> `fle-lsp` remains a fully standard Language Server Protocol implementation and can still be used with generic LSP clients in VS Code if needed.

## Multi-Editor Compatibility Notes

### LSP 3.16+ Features
- Features like `window/showDocument` are supported in VS Code but may not be available in other editors like Zed or older clients.
- **Server behavior**: The server detects these capabilities and falls back to `window/showMessage` if `showDocument` is unsupported.
