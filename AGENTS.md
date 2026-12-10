# AGENTS.md

Working notes for coding agents. The shared rules (setup, gates, commits, pull requests, writing style) are in [CONTRIBUTING.md](CONTRIBUTING.md); read it first. This file adds what an agent needs on top of it.

## Project

radice is an MCP server framework written in Taro and run on Lune. `src/radice/server.taro` dispatches decoded JSON-RPC messages; transports such as `src/radice/stdio.taro` read, dispatch and write; `deftool` in `src/radice/macros.taro` turns a typed parameter vector into a tool table with a derived input schema. [docs/design.md](docs/design.md) has the design and the phases.

## Commands

```sh
taro run tasks.taro ci                    # every gate; run before each push
taro run tasks.taro test                  # stdio transcripts only
taro run tasks.taro bless                 # rewrite tests/stdio/*.out.jsonl, then review the diff
taro fmt src                              # format in place (one path per call, taro#110)
taro check src                            # strict type check (one path per call, taro#110)
taro run examples/hello/server.taro < tests/stdio/hello.in.jsonl
taro src/radice/server.taro               # print the generated Luau
taro -e '(+ 1 2)'                         # evaluate an expression
```

## Learning Taro

Taro is young and changes between releases. Learn it from its repository, not from Fennel or Clojure habits:

- [README](https://github.com/joshrotenberg/taro/blob/main/README.md) and [docs/reference.md](https://github.com/joshrotenberg/taro/blob/main/docs/reference.md) list every form.
- [docs/fennel.md](https://github.com/joshrotenberg/taro/blob/main/docs/fennel.md) lists where Taro differs from Fennel.
- `taro file.taro` prints the generated Luau. Read it when a type error or a runtime error is unclear.
- `(print (macrodebug (deftool ...)))` shows a macro expansion.

Pitfalls found so far, each recorded in [docs/taro-friction.md](docs/taro-friction.md):

- Array types are `[T]`, not `{T}`. An optional array is `(| [T] nil)`; `[T]?` is not a type (taro#108).
- `(fn M.name ...)` needs a Luau identifier, so public functions are snake_case (taro#107).
- A function ending in a `case` whose branches end in calls that return nothing, such as `stdio.write`, fails `taro check`. End the function with `nil` (taro#106).
- `taro fmt` indents the body of a user macro such as `deftool` like call arguments. Keep its output; the `fmt` gate requires it (taro#109).
- An error caught with `pcall` reports a line of the generated Luau, not of the `.taro` file (taro#105).
- Macros receive `name: T` as the symbol `name:` followed by the type form, and `:key` as a symbol whose value starts with `:` (taro#112). Build forms with quasiquote; a hand-built form table crashes the compiler (taro#104).

## Rules

- When Taro has a gap or a doc hole, do not route around it silently. Add it to `docs/taro-friction.md` and file a short, factual issue on joshrotenberg/taro with a minimal reproduction; put the issue link next to any workaround.
- Do not write local substitutes for `taro test` (taro#91), the core library (taro#92) or `taro task` (taro#96). The hooks are listed in `docs/design.md`.
- The dispatcher only sees plain tables. Do not make `server.taro` depend on a macro.
- Keep wire names as the protocol spells them (`inputSchema`, `isError`).
- Encode with `radice.json`, not `serde.encode`, for anything sent to a client.
- `tests/stdio/*.in.jsonl` are literal protocol messages, written by hand. Regenerate `.out.jsonl` only with `bless`, and check every changed line.
- No AI attribution in commits, pull requests or issues: no co-author trailers and no generated-by footers.
