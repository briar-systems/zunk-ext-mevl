# zunk-ext-mevl

mevl for [zunk](https://github.com/briar-systems/zunk), through `mevl`.

With it, zunk's `lsp` tools work in `.mevl`: the model can look up the errors of a file without a build, and find definitions, uses and symbols without reading whole files.

## Installation

Get mevl 0.12.2 or later from https://github.com/briar-systems/mevl/releases. Then:

```sh
zunk install https://github.com/briar-systems/zunk-ext-mevl
```

zunk shows the permissions and asks. The extension may read the project and run `mevl`, and nothing else.

## What the server runs

zunk asks before the server starts in a project for the first time, since a language server can run code of the project. This one:

> Nothing. It reads the sources.

## Projects

The server works on the folder that has `extension.toml`, or on the whole workspace when there is none.

zunk offers `zunk modules ~/.cache/zunk/modules && mevl check --use ~/.cache/zunk/modules main.mevl` as a value for `check.command`. It never runs unless you choose it.

## Notes

In a workspace with an `extension.toml` the server also knows zunk's modules, so the calls of a zunk extension to `zunk.journal` and the others are checked, and hovering shows their documentation. They are those of the zunk that runs. For scripts of another host, name the folders with its modules in `mevl.modules`.

Opening zunk does not search for `extension.toml` or write modules. The first time `lsp` asks for the server command, even to decide which tools to offer, the extension searches the workspace and exports zunk's modules if needed. It checks again at each server start. If the command has changed since approval, try again to review the new one.

## Settings

| Setting | Default | Description |
|---|---|---|
| `mevl.server` | `"mevl"` | The language server's program |
| `mevl.modules` | `[]` | Folders with the modules a host gives its scripts, as for `mevl --use` |

`[setting.lsp.servers.mevl]` in zunk.toml changes the rest, such as `timeout`.

## Test

With `example/language-check` from the zunk repository installed, this tries the extension with the real server:

```sh
zunk -C test/project language-check
```

To check when modules are written, open a fresh copy of `test/project` in zunk. `.zunk/modules` should be absent until `lsp` asks for the command, for example with `/lsp status`. Start the server, then restart it with `/lsp restart mevl`. Missing or edited exports should be restored and unchanged ones should keep their timestamps. Without `extension.toml`, no modules should be exported.

## License

MIT
