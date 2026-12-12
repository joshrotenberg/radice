# Contributing to radice

radice is early. Issues and pull requests are welcome. These rules apply to everyone, people and coding agents alike. [AGENTS.md](AGENTS.md) adds working notes for agents.

## Setup

| Tool | Version | Source |
| --- | --- | --- |
| [Lune](https://github.com/lune-org/lune) | `rokit.toml` | `rokit install` |
| [Luau](https://luau.org) (`luau-analyze` for `taro check`) | `rokit.toml` | `rokit install` |
| [Taro](https://github.com/joshrotenberg/taro) | `TARO_REF` in `.github/workflows/ci.yml` | Built from source, below |

No Taro release includes `taro check` with Lune types yet; it ships in 0.2.0. Until then, build Taro from the commit CI uses:

```sh
rokit install
git clone https://github.com/joshrotenberg/taro.git ../taro
git -C ../taro checkout "$(sed -n 's/^  TARO_REF: //p' .github/workflows/ci.yml)"
(cd ../taro && lune run scripts/bundle.luau dist/taro.luau && lune build dist/taro.luau -o dist/taro)
export PATH="$PWD/../taro/dist:$PATH"
taro task ci
```

Once 0.2.0 is released, Taro moves into `rokit.toml` and the build step goes away.

Enable the commit message hook:

```sh
git config core.hooksPath .githooks
```

## Layout

| Path | Contents |
| --- | --- |
| `src/radice/init.taro` | Public API |
| `src/radice/server.taro` | Request dispatch and JSON-RPC errors |
| `src/radice/stdio.taro` | Stdio transport |
| `src/radice/json.taro` | JSON encoding with `null` and empty arrays |
| `src/radice/macros.taro` | `deftool`, read with `import-macros` |
| `examples/` | Runnable servers, each covered by a transcript |
| `tests/stdio/` | Transcripts: `<name>.in.jsonl` is sent to a server, `<name>.out.jsonl` is the exact expected output |
| `tasks.taro` | Project tasks; `taro tasks` lists them |
| `docs/design.md` | Design, phases and open questions |
| `docs/taro-friction.md` | Taro gaps and doc holes, each with its Taro issue |

## Gates

Run these before every push. CI runs the same task.

```sh
taro task ci
```

| Task | Runs |
| --- | --- |
| `fmt` | `taro fmt --check` on `src`, `examples`, `tests` and `tasks.taro` |
| `check` | `taro check` on the same paths: strict `luau-analyze` |
| `test` | The unit tests in `tests/*_test.taro` with `taro test`, then each transcript in `tests/stdio/` against its server |
| `ci` | `fmt`, `check`, `test` |

Format with `taro fmt <path>`. After a change that is meant to alter protocol output, run `taro task bless` to rewrite the expected transcripts, and review the diff before committing.

## Changes

- Open or find an issue first for anything larger than a bug fix.
- Cover new protocol behavior with transcript lines in `tests/stdio/`. Write the `.in.jsonl` lines by hand.
- Cover library functions with unit tests in `tests/*_test.taro`.
- Keep `docs/design.md` current when the design or the phases change.
- When Taro gets in the way, record it in `docs/taro-friction.md` and file an issue on [joshrotenberg/taro](https://github.com/joshrotenberg/taro/issues): what you tried, what happened, what you expected. Link the issue from any workaround in the code.
- Use Taro's own tools rather than local replacements: `taro test`, `taro task` and the core library `@taro/core`. Planned Taro work that radice waits on is listed under hooks in `docs/design.md`.

## Commits and pull requests

Commits and pull request titles are [Conventional Commits](https://www.conventionalcommits.org): `type(scope): summary`, where the scope is optional and free-form.

| Type | For |
| --- | --- |
| `feat` | New behavior |
| `fix` | A bug fix |
| `perf` | Faster code |
| `revert` | Undoing an earlier commit |
| `refactor`, `docs`, `test`, `ci`, `build`, `chore` | Changes that do not change behavior |

A `!` before the `:` marks a breaking change.

1. Branch from `main`, named for the change: `feat/...`, `fix/...`, `docs/...`.
2. Open a draft pull request early, with the plan in the body.
3. Run the gates before every push.
4. Mark the pull request ready when the work is complete and CI is green.
5. Close issues with one keyword each: `Closes #12. Closes #13.`

Pull requests are squash-merged, so the title becomes the commit on `main`. The `pr-title` workflow checks it.

## Writing style

Docs, comments, commit messages and pull requests are plain and factual: say what changed and why. No marketing language and no em dashes.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
