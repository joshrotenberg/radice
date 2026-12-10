# radice design

radice is a library for writing [MCP](https://modelcontextprotocol.io) servers in [Taro](https://github.com/joshrotenberg/taro). It runs on [Lune](https://github.com/lune-org/lune) and has no dependencies beyond Lune's built-in libraries. This page records the shape of the framework and the order of the work. It covers the plan, not only what exists today.

## Reference designs

| Project | Language | What radice takes from it |
| --- | --- | --- |
| [tower-mcp](https://github.com/joshrotenberg/tower-mcp) | Rust | The server as a request-to-response function, so transports and middleware wrap one call; tool builders that produce plain values |
| [snodo](https://github.com/joshrotenberg/snodo) | Elixir | Convenience layers compile down to the low-level structures and never the reverse; protocol dialects selected per connection; handler arguments keep the protocol's string keys; literal protocol vectors as tests |

## Principles

1. **One dispatch function.** `server.handle(server, message)` takes a decoded JSON-RPC message and gives the response, or nil for a notification. Transports read, call `handle` and write. Nothing in `handle` knows which transport called it.
2. **Macros produce data.** `deftool` expands to a plain `Tool` table: `{:name :description :inputSchema :call}`. The dispatcher only sees tables, so tools can also be written by hand or generated at run time.
3. **Wire names are kept.** Fields that go on the wire keep their protocol spelling (`inputSchema`, `protocolVersion`). Handlers receive arguments with the protocol's string keys.
4. **Lune only.** No other runtime dependency. JSON encoding is done in `radice.json` because Lune's `serde` cannot write `null` or an empty array.

## Layout

| Module | Role |
| --- | --- |
| `src/radice/init.taro` | Public API: `serve_stdio`, `handle`, `json`, and the `Tool` and `Server` types |
| `src/radice/server.taro` | Dispatch for `initialize`, `ping`, `tools/list`, `tools/call`; JSON-RPC errors |
| `src/radice/stdio.taro` | Newline-delimited stdio transport |
| `src/radice/json.taro` | Encoder with `json.null` and `json.array`; decoding through `serde` |
| `src/radice/macros.taro` | `deftool`, loaded with `import-macros` |

Public fields use snake_case (`serve_stdio`), because `(fn M.serve-stdio ...)` is rejected by the compiler ([taro#107](https://github.com/joshrotenberg/taro/issues/107)) and snake_case is what a Luau caller can write.

## deftool

```clojure
(import-macros {: deftool} :./radice/macros)

(deftool forecast "Weather forecast for a city."
  [city: string "City name"
   days: number? "Days ahead, 1 to 7"
   units: (| :metric :imperial nil)]
  (fetch-forecast city (or days 1) (or units :metric)))
```

expands to a local `forecast` bound to a `Tool` whose `call` binds each parameter from the arguments table, with its annotation, and runs the body. The input schema is derived from the parameter types at compile time:

| Taro type | JSON Schema |
| --- | --- |
| `string`, `number`, `boolean` | `{"type": ...}` |
| `T?`, `(\| T nil)` | The schema of `T`; the parameter is not required |
| `[T]` | `{"type": "array", "items": T}` |
| `{:k T ...}` | `{"type": "object", "properties": ..., "required": [...]}` |
| `{[string] T}` | `{"type": "object", "additionalProperties": T}` |
| `:a`, `"a"` | `{"const": "a"}` |
| `(\| :a :b)` | `{"enum": ["a", "b"]}` |
| `(\| A B)` | `{"anyOf": [A, B]}` |
| `any`, `unknown`, no annotation | `{}`; not required, since both admit nil |

A string after a parameter's type is its `description`. A tool's result becomes one text content item: strings as they are, other values encoded as JSON. An error raised by the body becomes a result with `isError: true` and the message as text, as MCP specifies for tool errors.

Limits of deriving from syntax:

- A macro sees forms, not types, so a type alias such as `Point` cannot be expanded. `deftool` stops with a compile error that says to write the type out. A later `defschema` macro could record shapes at compile time for `deftool` to look up.
- Luau has no integer type, so `integer`, `minimum`, `pattern` and other keywords cannot come from a Taro type. A later option table per parameter can add them.
- The return type is not used yet. It is the natural source for `outputSchema` and structured content.

## Protocol versions

The stub speaks the initialize-era revisions, `2025-11-25` and `2025-06-18`. `initialize` answers with the client's version when it is supported, and with `2025-11-25` otherwise. The `2026-07-28` revision, which drops `initialize` for stateless discovery, comes later as a second dialect selected per connection, as snodo does it.

## Phases

| Phase | Work |
| --- | --- |
| 1, this scaffold | stdio, `initialize`, `ping`, `tools/list`, `tools/call`, `deftool` |
| 2 | Validate arguments against the derived schema before `call`; `outputSchema` and structured content from return types; `notifications/cancelled`, progress and logging |
| 3 | Resources and prompts: `defresource`, `defprompt`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get` |
| 4 | Streamable HTTP through `@lune/net`, reusing `handle` |
| 5 | The `2026-07-28` dialect; pagination; a client |

## Known gaps in the stub

- Requests are handled one at a time, in order, and `stdio.readLine` blocks. Concurrent handling with `@lune/task` comes with cancellation in phase 2.
- `serde.decode` turns `null` into a missing key and `[]` into `{}`. A request whose `id` is `null` is treated as a notification, and arguments that are `null` read as absent.
- Arguments are not validated, so a tool body sees whatever the client sent.
- `deftool` binds every parameter, so a parameter the body does not use gets a `LocalUnused` warning from `taro check` at the `deftool` call.

## Hooks for unmerged Taro work

| Taro issue | Effect on radice |
| --- | --- |
| [#91](https://github.com/joshrotenberg/taro/issues/91) `taro test` | Unit tests go in `tests/*_test.taro`; the `test` task runs `taro test tests` next to the stdio transcripts |
| [#92](https://github.com/joshrotenberg/taro/issues/92) core library | Replace the loops in `server.find-tool` (first match), `json.sequence?` and the key sort in `json.encode` (keys, sort), and `run-task` in `tasks.taro` (first match) |
| [#91](https://github.com/joshrotenberg/taro/issues/91), [#92](https://github.com/joshrotenberg/taro/issues/92) bundled modules | The same resolver could let users require radice without a relative path |
| [#96](https://github.com/joshrotenberg/taro/issues/96) task runner | Delete the prelude in `tasks.taro`; run `taro task ci` |
| [#102](https://github.com/joshrotenberg/taro/issues/102) run by default | `taro examples/hello/server.taro` will run the server instead of printing Luau; update the README |

## Open questions

- Distribution: Taro has no way to depend on a library yet. Until it does, users vendor `src/radice` or build it to Luau with `taro build`. Publishing the built Luau through [pesde](https://pesde.dev) would also serve Luau users.
- Whether `deftool` should define the local, as now, or return the tool value so servers can build tool lists inline.
- How a tool reaches per-request context (progress, cancellation, logging): a second `call` argument, or a dynamic binding.
