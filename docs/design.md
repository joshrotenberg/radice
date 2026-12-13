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
| `src/radice/init.taro` | Public API: `serve-stdio`, `handle`, `json`, and the `Tool` and `Server` types |
| `src/radice/server.taro` | Dispatch for `initialize`, `ping`, `tools/list`, `tools/call`; JSON-RPC errors |
| `src/radice/stdio.taro` | Newline-delimited stdio transport |
| `src/radice/json.taro` | Encoder with `json.null` and `json.array`; decoding through `serde` |
| `src/radice/schema.taro` | `validate`: checks tool arguments against an input schema |
| `src/radice/macros.taro` | `deftool`, loaded with `import-macros` |

Public names are kebab-case (`serve-stdio`, `server.errors.invalid-params`), as in Taro's own libraries. A Luau caller indexes them with a string: `radice["serve-stdio"]`. Before [taro#107](https://github.com/joshrotenberg/taro/issues/107) was fixed, `(fn M.serve-stdio ...)` did not compile, so radice used snake_case.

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

A string after a parameter's type is its `description`. Before `call`, `tools/call` checks the arguments against `inputSchema` with `radice.schema`, which understands the keywords above and ignores others. A mismatch gives a tool result with `isError: true` and a message such as `Invalid arguments: point.y is required`, as the 2025-11-25 revision specifies for input validation (SEP-1303), so the model can correct the call; the body does not run. Arguments that are not an object give JSON-RPC error -32602. A tool's result becomes one text content item: strings as they are, other values encoded as JSON. An error raised by the body becomes a result with `isError: true` and the message as text, as MCP specifies for tool errors.

A result type, written after the parameters as in `fn`, annotates `call`, so `taro check` checks the body against it:

```clojure
(deftool weather "Current weather for a city."
  [city: string]
  -> {:city string :temperature number :conditions (| :sunny :cloudy)}
  (fetch-weather city))
```

A record or map result type also becomes the tool's `outputSchema`, derived as the input schema is; MCP allows only `type: "object"` at its root, so other result types, such as `string`, give no `outputSchema`, and a record type that allows nil is a compile error. A tool with an output schema answers with the value as `structuredContent` and as JSON text, as the spec asks for older clients. The server must match its own schema, so a result that does not is checked with `radice.schema` and reported as `isError: true` with `Invalid result: ...`.

Limits of deriving from syntax:

- A macro sees forms, not types, so a type alias such as `Point` cannot be expanded. `deftool` stops with a compile error that says to write the type out. A later `defschema` macro could record shapes at compile time for `deftool` to look up.
- Luau has no integer type, so `integer`, `minimum`, `pattern` and other keywords cannot come from a Taro type. A later option table per parameter can add them.

## Protocol versions

The stub speaks the initialize-era revisions, `2025-11-25` and `2025-06-18`. `initialize` answers with the client's version when it is supported, and with `2025-11-25` otherwise. The `2026-07-28` revision, which drops `initialize` for stateless discovery, comes later as a second dialect selected per connection, as snodo does it.

## Phases

| Phase | Work |
| --- | --- |
| 1, this scaffold | stdio, `initialize`, `ping`, `tools/list`, `tools/call`, `deftool` |
| 2 | Validate arguments against the derived schema before `call` (done); `outputSchema` and structured content from result types (done); `notifications/cancelled`, progress and logging |
| 3 | Resources and prompts: `defresource`, `defprompt`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get` |
| 4 | Streamable HTTP through `@lune/net`, reusing `handle` |
| 5 | The `2026-07-28` dialect; pagination; a client |

## Known gaps in the stub

- Requests are handled one at a time, in order, and `stdio.readLine` blocks. Concurrent handling with `@lune/task` comes with cancellation in phase 2.
- `serde.decode` turns `null` into a missing key and `[]` into `{}`. A request whose `id` is `null` is treated as a notification, arguments that are `null` read as absent, and an empty table passes validation as either an array or an object.
- `deftool` binds every parameter, so a parameter the body does not use gets a `LocalUnused` warning from `taro check` at the `deftool` call.

## Hooks for Taro work

| Taro issue | Effect on radice |
| --- | --- |
| [#111](https://github.com/joshrotenberg/taro/issues/111) depending on a library | Let users require radice without a relative path |

`@taro/core` ([#92](https://github.com/joshrotenberg/taro/issues/92)), `taro test` ([#91](https://github.com/joshrotenberg/taro/issues/91)), `taro task` ([#96](https://github.com/joshrotenberg/taro/issues/96)) and running a file by default ([#102](https://github.com/joshrotenberg/taro/issues/102)) are in use.

## Open questions

- Distribution: Taro has no way to depend on a library yet. Until it does, users vendor `src/radice` or build it to Luau with `taro build`. Publishing the built Luau through [pesde](https://pesde.dev) would also serve Luau users.
- Whether `deftool` should define the local, as now, or return the tool value so servers can build tool lists inline.
- How a tool reaches per-request context (progress, cancellation, logging): a second `call` argument, or a dynamic binding.
