# Contract: analysis engine

> Conventions C1–C9 in [CONTRACTS.md](../CONTRACTS.md) are binding and win on conflict. Read them first.

**Status: proposed. Nothing in this file is implemented.** The clauses of other contracts that this file contradicts are listed in EG.9. Each is amended by the code change that makes the new text true, never before.

An engine is an executable that turns one prompt into one JSON document by asking a model. `analyze` spawns it once per attempt. `analyze` keeps prompt assembly, schema validation, retries, corrections, the budget and the fallback report (`contracts/analyze.md` §5, §6). An engine knows nothing about reports, findings or retries.

```mermaid
flowchart LR
    A[analyze<br/>prompt, validate, retry, fallback] -- "request, stdin" --> E[engine executable]
    E -- "response, stdout" --> A
    E -- "HTTPS, bearer key" --> M[(model API)]
    K[/key file<br/>0400/] -. "read by the engine only" .-> E
```

### EG.1 Spawn

| Property | Rule |
|---|---|
| Selection | `ANALYZE_ENGINE` names the engine. `agy` selects the in-process agy path of `contracts/analyze.md`. Every other legal value is a row of the dispatch table in `internal/analyze` and is spawned as described here. An unknown value is exit 78 in `config.Load`, naming the variable. |
| Command | `openai` is `sentinel engine openai`, the running binary re-executed through `os.Executable()`. No shell. |
| Environment | `PATH`, `HOME`, `TMPDIR`, `TZ`, `LANG`, plus every variable with the one prefix the dispatch row declares (`OPENAI_` for `openai`). Nothing else. Every passed value is non-secret by contract (EG.6). |
| Streams | stdin is the request, then EOF. stdout is the response, capped at 1 MiB. stderr is discarded, and only its byte count is logged. |
| Process group | The engine runs in its own process group. On deadline or cancellation `analyze` sends SIGTERM to the group, then SIGKILL after 2 s. An engine must exit within 2 s of SIGTERM and must not leave a child outside its group. |
| Deadline | The per-attempt context of `contracts/analyze.md` §6. The request's `deadline_ms` repeats it for the engine's own use. The context is the authority. |

### EG.2 Request

One JSON document on stdin.

| Field | Type | Meaning |
|---|---|---|
| `version` | integer | `1` |
| `prompt` | string | the complete prompt, fenced and budgeted by `analyze`. The engine sends it unchanged as one user message. |
| `schema` | object | the JSON Schema the answer must satisfy (`report.schema.json` or the deep-dive schema). Opaque to `analyze`. |
| `deadline_ms` | integer | milliseconds left when the engine was spawned |

An engine that cannot parse the request, or reads a `version` it does not know, exits 65 without writing a response.

### EG.3 Response

One JSON document on stdout, then exit 0. Exactly one of `candidates` and `failure` is present.

```json
{"version": 1, "candidates": [{"source": "response", "body": "{\"status\":\"OK\", ...}"}]}
```

```json
{"version": 1, "failure": {"class": "transport", "diagnostic": "http 503"}}
```

| Field | Rule |
|---|---|
| `candidates` | one or more, in the engine's order of preference. `body` is one JSON document as a string, with markdown fences removed. `source` is a short literal that `analyze` logs as `via=`. |
| `failure.class` | one value of EG.4 |
| `failure.diagnostic` | optional, built under EG.5 |

How `analyze` reads it:

| Observation | Result |
|---|---|
| exit 0, one valid response document | as written |
| exit code other than 0 | `transport`. The exit status goes to the log line. No class is derived from an exit code. |
| stdout is not JSON, the document is followed by anything but whitespace, `version` is not 1, both or neither of `candidates` and `failure`, an empty `candidates`, an unknown `class` | `transport` |
| an unknown field | ignored |
| `diagnostic` of any length and content | passed through the same one-line sanitiser as today and cut to 200 runes before any use |
| the per-attempt context expired | `timeout`, whatever was written |
| the tick's context was cancelled | `context.Canceled` unchanged. No failure, no fallback. |

`analyze` walks the candidates in order and runs its validator on each. The first valid one wins. `invalid_json` and `schema_invalid` are derived from the last candidate, as today.

### EG.4 Failure classes

A class is a decision for the retry loop, not a cause.

| Class | Meaning | Retried | Correction |
|---|---|---|---|
| `missing` | the model endpoint or the engine's own prerequisite is not there | yes | none |
| `timeout` | the engine gave up waiting before the deadline | while the budget lasts | none |
| `transport` | the call failed for any other reason | yes | none |
| `empty` | a turn happened and produced no answer | yes | none |
| `refused_tool` | the model asked for a tool and was refused | yes | the refusal block, quoting the diagnostic |
| `unauthenticated` | a human has to act | no | |
| `not_delivered` | the request will fail the same way again | no | |

`refused_tool` may be produced only from the model transport's own structured error field. Never from a candidate body, never from free text.

### EG.5 Diagnostic

The diagnostic is the only engine output that reaches a log line, and on `refused_tool` a prompt. `analyze` bounds its length and shape. It cannot judge its content. Every engine therefore builds a diagnostic only from:

| Allowed | Never |
|---|---|
| the engine's own literal strings | a response body or any part of one |
| the HTTP status code | a URL, a host name, a header |
| the provider's error `type` or `code`, when it matches `^[a-z0-9_.-]{1,64}$` | the model's text |
| | the key, the key file's path, the prompt |

Each engine proves this with its own test: a failing call whose URL, response body and headers all carry a marker string, and a response that does not contain the marker.

### EG.6 Secrets

| Rule | Reason |
|---|---|
| The API key is a file, mounted read-only at `/run/secrets/openai_api_key` through compose `secrets:`. | `sentinel` parses log text an attacker can write. A key in its environment would sit in that process. |
| `OPENAI_API_KEY_FILE` holds the path. It is the only key-related variable. No variable holds the key. | the allowlist of EG.1 then carries no secret |
| Only the engine process opens the file. `sentinel` checks at startup that the path exists and logs one WARN if not. It never reads it. | same uid, so this is a discipline and not a permission boundary |
| The key is sent only as the `Authorization` header to `OPENAI_BASE_URL`. | |
| Never logged, never in a diagnostic, never in a prompt (C7). | |

### EG.7 The `openai` engine

Go, standard library only, compiled into `sentinel`. One HTTP POST per attempt. No tools are declared in the request, so the model has none to call and `refused_tool` cannot occur.

| Variable | Default | Meaning |
|---|---|---|
| `OPENAI_BASE_URL` | none, required | base of an OpenAI-compatible API, for example `https://api.openai.com/v1` |
| `OPENAI_MODEL` | none, required | model id |
| `OPENAI_API_KEY_FILE` | `/run/secrets/openai_api_key` | EG.6 |
| `OPENAI_RESPONSE_FORMAT` | `json_schema` | `json_schema`, `json_object` or `none` |
| `OPENAI_ALLOW_PLAINTEXT` | `0` | `1` permits an `http://` base URL |

The engine reads these itself. `internal/config` validates only their presence and enum values at startup, so a typo is exit 78 at start and not a fallback report per tick.

Request: `POST ${OPENAI_BASE_URL}/chat/completions`, `stream: false`, one user message, the HTTP timeout set to `deadline_ms`.

| `OPENAI_RESPONSE_FORMAT` | `response_format` sent |
|---|---|
| `json_schema` | `{"type":"json_schema","json_schema":{"name":"answer","schema":<reduced schema>}}` |
| `json_object` | `{"type":"json_object"}` |
| `none` | field omitted |

The reduced schema is the request's schema with `$schema`, `title`, `minLength`, `maxLength`, `pattern`, `minItems`, `maxItems`, `minimum` and `maximum` removed at every depth. Providers disagree on these keywords and some reject a request that carries one. The full schema is still enforced, by `analyze` on the answer. A constraint the provider did not enforce costs a retry, never a wrong report.

A base URL with scheme `http` is refused unless `OPENAI_ALLOW_PLAINTEXT=1`. The prompt holds log text and the host name, and it would cross the network unencrypted.

Mapping:

| Stimulus | Result |
|---|---|
| 200, a choice with non-empty `message.content` | one candidate, `source: "response"` |
| 200, no choice, empty content, or `finish_reason` of `length` or `content_filter` | `empty` |
| 401, 403 | `unauthenticated` |
| key file absent, unreadable or empty | `unauthenticated`, diagnostic `key file unreadable` |
| 400, 404, 413, 422 | `not_delivered` |
| 408, 429, 5xx | `transport` |
| connection refused, DNS failure, TLS failure | `missing` |
| the HTTP timeout fired | `timeout` |
| a response body over 1 MiB, or one that is not JSON | `transport` |
| plain `http` refused, a required variable empty | exit 78, which `analyze` reads as `transport` |

### EG.8 Tests

| Layer | Proves | How |
|---|---|---|
| read side | every row of EG.3, the process-group kill, the environment allowlist, the stdout cap | `analyze` tests against a stub engine that prints canned bytes. The test binary re-executes itself as the stub through `TestMain`. |
| conformance | any engine answers the fixture requests within the grammar of EG.3 and EG.4, and keeps the bound of EG.3 on a 500-rune multi-line diagnostic | one helper, `enginetest.Conform(t, argv, env)`, called from each engine's tests |
| engine | every row of EG.7's mapping, the reduced schema, the marker test of EG.5, that the key appears in no output | the engine's `Main(stdin, stdout, env)` called in-process against `httptest.Server` |
| end to end | a diagnostic reaches the log and never a report | one `analyze` test through the real spawn path and a stub engine |
| container | the engine runs under the production flags and answers through a model endpoint stub inside the container | `test/container_test.go` |

`Deps` keeps one function value for the model call. `DefaultDeps` fills it with the spawn. The existing stub-based tests keep their call sites.

### EG.9 Clauses this contract changes

Applied by the code change that makes each true.

| Clause | Today | Becomes |
|---|---|---|
| C1 layout | `analyze` owns the agy call | adds `internal/engine` (wire types), `internal/engine/openai`, `internal/engine/enginetest`. Engines read their own environment. |
| C2 CLI | no `engine` verb | `sentinel engine <name>`, exits 0, 65, 78, 1 |
| C3 | `AGY_*` only | `ANALYZE_ENGINE`, the `OPENAI_*` rows of EG.7 |
| C4 | `/run/secrets/agy` | adds `/run/secrets/openai_api_key` |
| C7 | the exception names agy's envelope `error` field | the exception names the engine diagnostic of EG.5, same bound, same two sinks |
| C8 | no subprocess between components | the engine is the one spawned component. Its exit code carries no class. |
| `analyze.md` §5, §6 steps 4 and 5, D7 | keyed on agy errors | keyed on the classes of EG.4. Reason codes keep their spelling while `ANALYZE_ENGINE=agy` remains selectable. |
| `runtime.md` R1, R2 | exec list is `journalctl`, `sensors -j`, `agy` | adds the engine |
| `runtime.md` R4, C10 | no `secrets:` block | the key file secret, the new variables |

When the agy path is removed, its clauses are deleted and not moved: `AGY_*` in C3, the `agy-home/` entry and its housekeeping in C4 and R2, E20, the agy binary in R1, `/run/secrets/agy` in R4. The `agy_*` reason codes are renamed in the same change, because it is deploy-visible anyway.
