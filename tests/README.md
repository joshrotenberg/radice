# Tests

| Path | Contents |
| --- | --- |
| `stdio/<name>.in.jsonl` | JSON-RPC lines sent to a server's stdin, written by hand |
| `stdio/<name>.out.jsonl` | The exact stdout expected, written by `taro run tasks.taro bless` |
| `stdio/*_server.taro` | Servers used only by the transcripts |

`tasks.taro` maps each transcript name to its server in the `transcripts` table. `examples/hello/server.taro` has the `hello` transcript.

Unit tests will live here as `*_test.taro` once `taro test` exists ([joshrotenberg/taro#91](https://github.com/joshrotenberg/taro/issues/91)), and the `test` task will run them alongside the transcripts.
