# Tests

| Path | Contents |
| --- | --- |
| `stdio/<name>.in.jsonl` | JSON-RPC lines sent to a server's stdin, written by hand |
| `stdio/<name>.out.jsonl` | The exact stdout expected, written by `taro task bless` |
| `stdio/*_server.taro` | Servers used only by the transcripts |

`tasks.taro` maps each transcript name to its server in the `transcripts` table. `examples/hello/server.taro` has the `hello` transcript.

`*_test.taro` files are unit tests, run by `taro test tests`. The `test` task runs them, then the transcripts.
