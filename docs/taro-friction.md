# Taro friction log

Gaps and doc holes in [Taro](https://github.com/joshrotenberg/taro) found while building radice, learning Taro only from its repository docs. Each filed item links its issue; the workaround column says what radice does until it is resolved. The log started at Taro commit `5bf758b`; CI now builds `df757c5` (both after 0.1.0, before 0.2.0).

## Filed

| Issue | Gap | Kind | Workaround in radice |
| --- | --- | --- | --- |
| [taro#104](https://github.com/joshrotenberg/taro/issues/104) | A macro that returns a form table built by hand crashes the compiler (`src/taro:260: attempt to concatenate nil with string`) | Bug | `deftool` builds every form with quasiquote and `,@` |
| [taro#106](https://github.com/joshrotenberg/taro/issues/106) | A tail `case` whose branches end in calls returning no values fails `taro check` (`Expected this to be '()', but got 'nil'`) | Bug | None in use; the `tasks.taro` prelude that needed it is gone |
| [taro#109](https://github.com/joshrotenberg/taro/issues/109) | `taro fmt` indents the bodies of user macros (`deftool`, `task`) as call arguments | Tooling | Keep the formatter's layout |
| [taro#111](https://github.com/joshrotenberg/taro/issues/111) | No way to depend on a Taro library from another project | Tooling | Examples and tests use relative paths into `src/` |
| [taro#112](https://github.com/joshrotenberg/taro/issues/112) | The reference does not say how `name: T`, keywords and literals appear as forms in a macro | Docs | Probed with `view` and a form walker |
| [taro#103](https://github.com/joshrotenberg/taro/issues/103) (comment) | No documented project layout or setup for a project that is not Taro itself | Docs, tooling | This repository's layout, reported on the `taro new` issue |

## Fixed

| Issue | Gap | Fixed in |
| --- | --- | --- |
| [taro#105](https://github.com/joshrotenberg/taro/issues/105) | An error caught with `pcall` reported the generated Luau line under the `.taro` name | taro#134 |
| [taro#110](https://github.com/joshrotenberg/taro/issues/110) | `taro fmt` and `taro check` took one path each | taro#119 |
| [taro#139](https://github.com/joshrotenberg/taro/issues/139) | `taro task` printed nothing for the tasks it ran, and `sh!` did not show the command, so a CI log did not say which task or command failed | taro#140 |
| [taro#141](https://github.com/joshrotenberg/taro/issues/141) | A `type` test on an `any` field narrows it to `table`, which fails `taro check`; undocumented. It is Luau's refinement, now in the reference's "Writing code that passes `check`", so `radice.schema` keeps reading fields into locals | taro#142 |
| [taro#108](https://github.com/joshrotenberg/taro/issues/108) | `[T]?` was not an optional type; the error pointed at the record, and `taro fmt` rewrote it to `[T] ?`. It is now a reader error at the `?` that says to write `(\| T nil)`, which `radice.schema` does | taro#143 |
| [taro#144](https://github.com/joshrotenberg/taro/issues/144) | A local bound to a table literal without an optional field is not the record type, and the diagnostic gives no reason; undocumented. It is Luau's inference, now in "Writing code that passes `check`", so `deftool` keeps giving `:outputSchema` as a typed `nil` | taro#145 |
| [taro#107](https://github.com/joshrotenberg/taro/issues/107) | `(fn M.handle-line ...)` was rejected, which blocked names like `starts-with?` proposed in taro#92, so radice's exported names were snake_case. It now compiles to `M["handle-line"] = function`, and radice's names are kebab-case | taro#146 |
| [taro#91](https://github.com/joshrotenberg/taro/issues/91), [taro#96](https://github.com/joshrotenberg/taro/issues/96) | No `taro test` and no task runner, so `tasks.taro` carried its own `task` macro. A `tasks.taro` that still defines `task` now fails with `macro task is already defined` | taro#113, taro#118 |

## Not filed

| Item | Why not filed |
| --- | --- |
| No release includes `taro check` with Lune types | Already merged (taro#99); release 0.2.0 is pending (taro#100). CI builds Taro from a commit until then |
| `taro --version` at an unreleased commit prints the last release, `0.1.0` | Expected with release-please; noted so a pinned commit is not mistaken for 0.1.0 |
| Lune's `serde` cannot encode `null` or an empty array | A Lune limit, not a Taro one. `radice.json` encodes instead |
| `taro check` reports `LocalUnused` at a `deftool` call for parameters the body does not use | radice can avoid it by binding only the parameters the body mentions |
