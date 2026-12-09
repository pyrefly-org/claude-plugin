# pyrefly-lsp

A [Claude Code](https://code.claude.com) plugin that connects Claude to [Pyrefly](https://pyrefly.org), a fast type checker and language server for Python. Claude gets Pyrefly's type errors, go-to-definition, find-references and hover information for `.py` and `.pyi` files.

## Requirements

The plugin does not bundle Pyrefly. Install it so that `pyrefly` is on your `PATH`:

```bash
pip install pyrefly
```

## Installation

Install it from the Claude plugin directory, or add this repository as a marketplace:

```
/plugin marketplace add pyrefly-org/claude-plugin
/plugin install pyrefly-lsp@pyrefly
```

## What it runs

The plugin starts `pyrefly lsp` as a local language server for Python files in your project. Pyrefly reads your project's `pyrefly.toml` or `pyproject.toml`, as it does on the command line. The plugin sends no data anywhere and stores nothing.

## Links

- [Pyrefly IDE documentation](https://pyrefly.org/en/docs/IDE/)
- [Pyrefly source](https://github.com/pyrefly-org/pyrefly)
- Report issues at [pyrefly-org/pyrefly](https://github.com/pyrefly-org/pyrefly/issues)

## License

MIT, see [LICENSE](LICENSE).
