# Sage for VS Code

VS Code extension for the [Sage programming language](https://github.com/sagelang/sage).

## Features

- Syntax highlighting (TextMate grammar)
- Real-time error diagnostics via LSP
- Auto-indentation

## Requirements

The `sage` CLI must be installed and available in your PATH:

```bash
# Homebrew
brew install sagelang/sage/sage

# Cargo
cargo install sage-lang
```

## Extension Settings

This extension uses the Sage language server (`sage sense`) for diagnostics. No additional configuration required.

## Release Notes

See [CHANGELOG.md](CHANGELOG.md) for version history.

## License

MIT
