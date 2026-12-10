# radice

[![ci](https://github.com/joshrotenberg/radice/actions/workflows/ci.yml/badge.svg)](https://github.com/joshrotenberg/radice/actions/workflows/ci.yml)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

radice is a framework for [Model Context Protocol](https://modelcontextprotocol.io) servers written in [Taro](https://github.com/joshrotenberg/taro), a Lisp that compiles to typed [Luau](https://luau.org). Servers run on [Lune](https://github.com/lune-org/lune).

> **Status: scaffold.** The stdio transport answers `initialize`, `ping`, `tools/list` and `tools/call`. Resources, prompts and HTTP are planned; see the [design](docs/design.md).

```clojure
(import-macros {: deftool} :../../src/radice/macros)
(local radice (require :../../src/radice))

(deftool greet "Greet someone by name."
         [name: string "Who to greet"
          excited: boolean? "End with an exclamation mark"]
         (.. "Hello, " name (if excited "!" ".")))

(radice.serve_stdio {:name "hello" :version "0.1.0" :tools [greet]})
```

`deftool` derives the tool's input schema from the parameter types: `name` is a required string, and `excited` is an optional boolean because its type admits nil.

## Running

radice needs Lune, Luau and a Taro build that includes `taro check` with Lune types; [CONTRIBUTING.md](CONTRIBUTING.md#setup) shows how to install them.

```sh
taro run examples/hello/server.taro      # a stdio MCP server
taro run tasks.taro                      # list the project tasks
taro run tasks.taro ci                   # format check, strict type check, stdio transcripts
```

To use the example from an MCP client, register the command `taro run examples/hello/server.taro`, with this repository as the working directory.

## Layout

| Path | Contents |
| --- | --- |
| `src/radice/` | The library: dispatch, stdio transport, JSON encoding, `deftool` |
| `examples/` | Runnable servers |
| `tests/` | Stdio transcripts and their servers; unit tests once `taro test` exists |
| `tasks.taro` | Project tasks: `fmt`, `check`, `test`, `bless`, `ci` |
| `docs/design.md` | Design and phases |
| `docs/taro-friction.md` | Taro gaps found while building radice, with their issues |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Coding agents start at [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
