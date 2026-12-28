# slab-ext-mevl

mevl for [slab](https://github.com/briar-systems/slab), through `mevl`.

With it, slab's `lsp` tools work in `.mevl`: the model can look up the errors of a file without a build, and find definitions, uses and symbols without reading whole files.

## Installation

Get mevl 0.12.2 or later from https://github.com/briar-systems/mevl/releases. Then:

```sh
slab install https://github.com/briar-systems/slab-ext-mevl
```

slab shows the permissions and asks. The extension may read the project and run `mevl`, and nothing else.

## What the server runs

slab asks before the server starts in a project for the first time, since a language server can run code of the project. This one:

> Nothing. It reads the sources.

## Projects

The server works on the folder that has `extension.toml`, or on the whole workspace when there is none.

slab offers `slab modules ~/.cache/slab/modules && mevl check --use ~/.cache/slab/modules main.mevl` as a value for `check.command`. It never runs unless you choose it.

## Notes

In a workspace with an `extension.toml` the server also knows slab's modules, so the calls of a slab extension to `slab.journal` and the others are checked, and hovering shows their documentation. They are those of the slab that runs. For scripts of another host, name the folders with its modules in `mevl.modules`.

## Settings

| Setting | Default | Description |
|---|---|---|
| `mevl.server` | `"mevl"` | The language server's program |
| `mevl.modules` | `[]` | Folders with the modules a host gives its scripts, as for `mevl --use` |

`[setting.lsp.servers.mevl]` in slab.toml changes the rest, such as `timeout`.

## Test

With `example/language-check` from the slab repository installed, this tries the extension with the real server:

```sh
slab -C test/project language-check
```

## License

MIT
