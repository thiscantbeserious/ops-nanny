# Contract: analysis engine

> Conventions C1–C9 in [CONTRACTS.md](../CONTRACTS.md) are binding and win on conflict. Read them first.

**Status: proposed. Nothing in this file is implemented.** The clauses of other contracts that this file contradicts are listed in EG.9. Each is amended by the code change that makes the new text true, never before.

An engine turns one prompt into one JSON document by asking a model. `analyze` calls it once per attempt. `analyze` keeps prompt assembly, schema validation, retries, corrections, the budget and the fallback report (`contracts/analyze.md` §5, §6). An engine knows nothing about reports, findings or retries.

```mermaid
flowchart LR
    A[analyze<br/>prompt, validate, retry, fallback] -- "request, stdin" --> E[engine executable]
    E -- "response, stdout" --> A
    E -- "HTTPS, bearer key" --> M[(model API)]
    K[/key file<br/>0400/] -. "read by the engine only" .-> E
```

### EG.0 The seam inside `analyze`

```go
// internal/engine
type Request struct {
    Prompt   string
    Schema   []byte        // one JSON Schema document
    Deadline time.Duration // time left for this attempt
}
type Candidate struct{ Source, Body string }
type Answer struct{ Candidates []Candidate } // at least one
type Failure struct {
    Class      Class
    Diagnostic string // already sanitised and bounded (EG.3)
    Err        error  // log line only: this project's literals, the exit status, the bounded diagnostic
}

// internal/analyze
type Deps struct {
    Ask func(ctx context.Context, req engine.Request) (*engine.Answer, error)
    // ...
}
```

`Ask` returns an `*engine.Failure` or the context's error unchanged. `DefaultDeps` fills it from `ANALYZE_ENGINE`:

| Value | `Ask` is |
|---|---|
| `agy` | the in-process agy call. It writes its own schema file, runs agy, and maps the result to candidates and classes by the table below. |
| `openai` | the spawn of EG.1 |

An unknown value is exit 78 in `config.Load`, naming the variable. The set of values is compiled in. The variable never holds a path.

agy results as classes, first matching row:

| agy observation | Class |
|---|---|
| binary not found | `missing` |
| killed by the attempt deadline | `timeout` |
| an OAuth marker, whatever the exit code | `unauthenticated` |
| non-zero exit, envelope error naming a denied tool call | `refused_tool` |
| any other non-zero exit, agy's own print timeout included | `transport` |
| zero input tokens | `not_delivered` |
| exit 0 with output that is not an envelope, `CANCELED` or `ERROR` with tokens spent, or an empty response | `empty` |
| `structured_output` and `response` | two candidates in that order, sources `structured_output` and `response` |

Retry, correction and fallback key on the class alone (EG.4).

### EG.1 Spawn

| Property | Rule |
|---|---|
| Command | `sentinel engine openai`, the running binary re-executed through `os.Executable()`. No shell. A spawn that fails to start is `transport`. |
| Environment | `PATH`, `HOME`, `TMPDIR`, `TZ`, `LANG`, plus every variable with the one prefix the engine's dispatch row declares (`OPENAI_` for `openai`). Nothing else. Every passed value is non-secret by contract (EG.6). |
| Streams | stdin is the request, then EOF. stdout is the response. stderr is discarded, and only its byte count is logged. |
| Process group | The engine runs in its own process group. On deadline or cancellation `analyze` sends SIGTERM to the group, and SIGKILL to the group 2 s later. An engine must exit within 2 s of SIGTERM. |
| Deadline | The per-attempt context of `contracts/analyze.md` §6, bounded by `AGY_HARD_TIMEOUT` for every engine. The request's `deadline_ms` repeats it for the engine's own use. The context is the authority. |

### EG.2 Request

One JSON document on stdin.

| Field | Type | Meaning |
|---|---|---|
| `version` | integer | `1` |
| `prompt` | string | the complete prompt, fenced and budgeted by `analyze`. The engine sends it byte for byte as the one user message. |
| `schema` | object | the JSON Schema the answer must satisfy (`report.schema.json` or the deep-dive schema). Opaque to `analyze`. |
| `deadline_ms` | integer | milliseconds left when the engine was spawned |

An engine may add one system message of its own. It is built only from the engine's literal text and the `schema` value.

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
| `candidates` | one or more, in the engine's order of preference. `body` is the model's answer text with markdown fences removed. It is not required to be valid JSON: `analyze` classifies a body that does not parse as `invalid_json` and answers with the validator correction. |
| `candidates[].source` | matches `^[a-z_]{1,32}$`. `analyze` logs it as `via=`. |
| `failure.class` | one value of EG.4 |
| `failure.diagnostic` | optional, built under EG.5 |

How `analyze` reads it, first matching row:

| Observation | Result |
|---|---|
| the tick's context was cancelled | `context.Canceled` unchanged. No failure, no fallback. |
| the per-attempt context expired | `timeout`, whatever was written |
| more than 1 MiB on stdout | reading stops, the group is killed, `transport` |
| exit code other than 0 | `transport`. The exit status goes to the log line. No class is derived from an exit code. |
| stdout is not JSON, the document is followed by anything but whitespace, `version` is not 1, both or neither of `candidates` and `failure`, an empty `candidates`, a `source` outside its pattern, an unknown `class` | `transport` |
| an unknown field | ignored |
| one valid response document | as written, with `diagnostic` passed through the one-line sanitiser and cut to 200 runes before any use |

`analyze` walks the candidates in order and runs its validator on each. The first valid one wins. `invalid_json` and `schema_invalid` are derived from the last candidate.

### EG.4 Failure classes

A class is a decision for the retry loop, not a cause.

| Class | Meaning | Retried | Pause before the retry | Correction |
|---|---|---|---|---|
| `missing` | the engine or the model endpoint is not there | yes | 2 s | none |
| `timeout` | the wait ended at or before the deadline | while the budget lasts | none | none |
| `transport` | the call failed for any other reason | yes | 2 s | none |
| `empty` | a turn happened and produced no usable answer | yes | none | none |
| `refused_tool` | the model asked for a tool and was refused | yes | none | the refusal block, quoting the diagnostic |
| `unauthenticated` | a human has to act | no | | |
| `not_delivered` | the request will fail the same way again | no | | |

The pause is cut short by the phase budget and by cancellation. Without it four rate-limit answers exhaust the attempts within a second.

`refused_tool` may be produced only from the model transport's own structured error field. Never from a candidate body, never from free text.

Reason code in the log and phrase in the fallback report:

| Class | `ANALYZE_ENGINE=agy` | any other engine | Phrase for any other engine |
|---|---|---|---|
| `missing` | `agy_missing` | `engine_missing` | model endpoint unreachable |
| `timeout` | `agy_timeout` | `engine_timeout` | analyzer timed out |
| `transport`, `refused_tool` | `agy_failed` | `engine_failed` | model call failed |
| `empty` | `agy_empty` | `engine_empty` | analyzer returned no answer |
| `unauthenticated` | `agy_unauth` | `engine_unauth` | analyzer not authenticated |
| `not_delivered` | `agy_empty` | `engine_rejected` | model endpoint rejected the request |

The agy phrases are those of `contracts/analyze.md` §5. `invalid_json`, `schema_invalid` and `internal_error` do not depend on the engine.

### EG.5 What of an engine's output reaches a log line or a prompt

| Output | Reaches | Bound |
|---|---|---|
| `source` | the log | its pattern (EG.3) |
| `diagnostic` | the log, and on `refused_tool` the fenced correction | sanitised, 200 runes (EG.3) |
| candidate body | the validator. Its message can quote values of the body, and reaches the log and the fenced correction. | one-line sanitiser and 300 runes, applied before both sinks |
| `Failure.Err` | the log | holds only this project's literal strings, the exit status and the bounded diagnostic |
| stderr | nothing, byte count only | |

`analyze` bounds the length and shape of a diagnostic. It cannot judge its content. Every engine therefore builds a diagnostic only from:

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
| On the host the file is owned by uid 10001 with mode `0400`. | A compose file secret is a bind mount. It keeps the host file's owner and mode, and the container has no capability to override them. |
| `OPENAI_API_KEY_FILE` holds the path. No variable holds the key. | the allowlist of EG.1 then carries no secret |
| Only the engine process reads the file. With `ANALYZE_ENGINE=openai`, `sentinel` opens and closes it once at startup without reading, and logs one WARN if that fails. | An existence check passes for a file the process cannot open. Same uid, so "only the engine reads" is a discipline and not a permission boundary. |
| The key is sent only as the `Authorization` header to the host of `OPENAI_BASE_URL`. Redirects are never followed. | a redirect would resend the prompt, and for some targets the key, to another host or over plain HTTP. With `OPENAI_ALLOW_PLAINTEXT=1` the key itself crosses the network unencrypted. |
| Never logged, never in a diagnostic, never in a prompt (C7). | |

Mount sources. A compose mount whose source is absent stops the container, so both credential sources have a default under the stack directory that `install.sh` creates empty. `install.sh` writes `AGY_CREDENTIALS_DIR` into `.env` only when that directory exists on the host.

| Mount | Source | Created as |
|---|---|---|
| `/run/secrets/openai_api_key` | `${OPENAI_API_KEY_SOURCE:-<stack dir>/secrets/openai_api_key}` | empty file, 10001, `0400` |
| `/run/secrets/agy` | `${AGY_CREDENTIALS_DIR:-<stack dir>/secrets/agy}` | empty directory, 10001, `0700` |

The `secrets/` directory is ignored by git. The engine trims surrounding whitespace from the key. A key file that is empty after trimming is `unauthenticated`.

### EG.7 The `openai` engine

Go, standard library only, compiled into `sentinel`. One HTTP POST per attempt. No tools are declared in the request, so the model has none to call and `refused_tool` cannot occur.

| Variable | Default | Meaning |
|---|---|---|
| `OPENAI_BASE_URL` | none | base of an OpenAI-compatible API, for example `https://api.openai.com/v1` |
| `OPENAI_MODEL` | none | model id |
| `OPENAI_API_KEY_FILE` | `/run/secrets/openai_api_key` | EG.6 |
| `OPENAI_RESPONSE_FORMAT` | `json_schema` | `json_schema`, `json_object` or `none` |
| `OPENAI_ALLOW_PLAINTEXT` | `0` | `1` permits an `http://` base URL. The prompt and the API key then cross the network unencrypted. |

The engine reads these itself. `config.Load` checks them only when `ANALYZE_ENGINE=openai`: base URL and model present, the base URL's scheme `https` or permitted `http`, the enum values legal. A violation is exit 78 at startup, naming the variable. With `ANALYZE_ENGINE=agy` the variables are ignored. With `ANALYZE_ENGINE=openai` the agy credential seeding, the agy home housekeeping and their log lines do not run.

Request: `POST ${OPENAI_BASE_URL}/chat/completions`, `stream: false`, the HTTP timeout set to `deadline_ms`, redirects not followed. Two messages:

| Role | Content |
|---|---|
| `system` | `Answer with exactly one JSON document that satisfies this JSON Schema. No other text.` followed by the request's complete `schema` |
| `user` | the request's `prompt` |

The system message carries the complete schema in every mode, because it is the only place the model sees the length limits and, outside `json_schema` mode, the field names.

| `OPENAI_RESPONSE_FORMAT` | `response_format` sent |
|---|---|
| `json_schema` | `{"type":"json_schema","json_schema":{"name":"answer","schema":<reduced schema>}}`. `strict` is not sent. |
| `json_object` | `{"type":"json_object"}` |
| `none` | field omitted |

The reduced schema is the request's schema with `$schema`, `title`, `minLength`, `maxLength`, `pattern`, `minItems`, `maxItems`, `minimum` and `maximum` removed at every depth. Providers disagree on these keywords and some reject a request that carries one. `strict` is not sent because strict mode requires every property to be listed in `required`, and the report schema has optional properties. Provider-side enforcement is therefore best effort. The full schema is enforced by `analyze` on the answer. A constraint the provider did not enforce costs a retry, never a wrong report.

Mapping, first matching row:

| Stimulus | Result |
|---|---|
| key file absent, unreadable or empty | `unauthenticated`, diagnostic `key file unreadable` |
| connection refused, DNS failure, TLS failure | `missing` |
| the HTTP timeout fired | `timeout` |
| 401, 402, 403 | `unauthenticated` |
| 408, 429, 5xx | `transport` |
| any 3xx, any other 4xx | `not_delivered` |
| a response body over 1 MiB, or a 200 whose body is not JSON | `transport` |
| 200, `finish_reason` of `length` or `content_filter`, whatever the content | `empty` |
| 200, no choice or empty `message.content` | `empty` |
| 200, a choice with non-empty `message.content` | one candidate, `source: "response"` |
| anything else: connection reset, no route, a body that ends early, a 2xx other than 200 | `transport` |

A required variable that is empty, or a refused `http` base URL, is exit 78. `config.Load` has already rejected both at startup, so this path is reached only by `sentinel engine openai` run by hand.

### EG.8 Tests

| Layer | Proves | How |
|---|---|---|
| read side | every row of EG.3, the sanitiser on a 500-rune multi-line diagnostic, a `refused_tool` failure reaching the fenced correction and nothing else, the group kill, the environment allowlist | `analyze` tests against a stub engine that prints canned bytes. The test binary re-executes itself as the stub through `TestMain`. |
| conformance | an engine answers the fixture requests within the grammar of EG.3 and EG.4, and exits 65 on a bad request | one helper, `enginetest.Conform(t, argv, env)`, called from each engine's tests |
| engine | every row of EG.7's mapping, the two messages, the reduced schema, no redirect followed, the marker test of EG.5, that the key appears in no output | the engine's `Main(stdin, stdout, env)` called in-process against `httptest.Server` |
| end to end | a diagnostic reaches the log and never a report | one `analyze` test through the real spawn path and a stub engine |
| container | the engine runs under the production flags and answers through a model endpoint stub inside the container. A key file owned by root with mode `0400` gives the startup WARN and `unauthenticated` on the attempt. | `test/container_test.go` |

Tests that stub the model call do so through `Deps.Ask`.

### EG.9 Clauses this contract changes

Applied by the code change that makes each true.

With the seam and `ANALYZE_ENGINE`:

| Clause | Becomes |
|---|---|
| C1 layout | adds `internal/engine` (wire types, classes, the sanitiser) |
| C3, `runtime.md` R4, the compose variable test of R8 | `ANALYZE_ENGINE`, default `agy` |
| `analyze.md` §5, §6 steps 4 and 5, D7, §9 | keyed on the classes of EG.4. `Deps.RunAgy` becomes `Deps.Ask`. The prompt temp file goes (§8). The 2 s pause is added to D7. The validator message is sanitised and cut to 300 runes before it is logged, not only before it is quoted. The deep dive walks candidates like triage does. |
| C7 | the exception names the engine diagnostic of EG.5, same bound, same two sinks. For agy the diagnostic is the envelope's `error` field, so the agy path keeps its exception under the new wording. |

With the `openai` engine:

| Clause | Becomes |
|---|---|
| C1 layout | adds `internal/engine/openai`, `internal/engine/enginetest`. Engines read their own environment. |
| C2 CLI | `sentinel engine <name>`, exits 0, 65, 78, 1 |
| C3, `analyze.md` §2.1 | the `OPENAI_*` rows of EG.7 |
| C4 | adds `/run/secrets/openai_api_key` |
| C8 | the engine is the one spawned component. Its exit code carries no class. |
| C9 | the stubbed external binaries include the engine |
| `analyze.md` §5 | the `engine_*` codes and phrases of EG.4 |
| `runtime.md` R1, R2, R7 | the exec list adds the engine. agy seeding and housekeeping run only with `ANALYZE_ENGINE=agy`. |
| `runtime.md` R4, R5, R8 | the `secrets:` block and the mount defaults of EG.6, replacing the note that `secrets:` is not used. `install.sh` creates the `secrets/` directory. |
| ARCHITECTURE.md | the analysis path and its diagram |

With the removal of agy, clauses are deleted and not moved:

| Clause | Change |
|---|---|
| C3, R4 | `AGY_*` removed. `AGY_HARD_TIMEOUT` becomes `ANALYZE_TIMEOUT`, without the print+30 s floor. `ANALYZE_ENGINE` defaults to `openai`. |
| C4, `state.md` health window, the health-window rows of R2 and R8 | the formula reads `ANALYZE_TIMEOUT`. `agy-home/` leaves the whitelist. |
| R1 | the agy binary and its build arguments |
| R2, E20 | seeding, tool policy, prune, state clear, and the process-wide `HOME` they set |
| `analyze.md` §5, EG.0, EG.4 | the `agy_*` codes and the agy rows |
