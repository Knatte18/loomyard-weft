```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds through concrete inputs.

## Per-function list

- `Exchange.read`: tried GET, HEAD, PATCH and a GraphQL POST. Correct: a POST counts as a change.
- `Exchange.matches` / `sameBody`: tried `""` against `""`, reordered JSON keys with extra whitespace, and invalid JSON against unequal text. Correct.
- `describe`: tried a path with a query and a body, and an empty query. Correct.
- `NewReading`:
  - `false` with an error keeps both the value and the error.
  - A nil value with a nil error gives a bare step.
  - A zero `Status` encodes. Correct.
- `encodeJSON` / `decodeJSON`: tried `'` and `&lt;` with HTML escaping off. Correct.
- `Save` / `Load` / `Embedded` / `Names`: tried a missing dir, and a testdata dir holding only `README.md` (gives no names). Correct.
- `Bindings.withAPI` / `longestFirst`: tried equal-length values. They order by name, which is deterministic. Correct, but see F6 for the case where two values are equal.
- `placehold`: tried an empty `{head}` (skipped) and the owner `github` after `{api}`, which replaces the longer value first. Correct.
- `placeholdPath`: three cases.
  - `"/repos/o/r/rules/branches/main"`: correct.
  - Base `rel/1` (slash, under 6 bytes): **wrong**. Neither segment equals the value and it is too short for substring replacement, so it stays literal (F5).
  - owner == repo: **wrong** (F6).
- `mapQuery`: `head=%7Bowner%7D%3Atask` round-trips. An empty query gives `""`. A semicolon query drops pairs, but the same way on both sides. Correct.
- `mapReading`: an error text with a short `{number}`/owner/base: **wrong** (F3).
- `asJSONString`: the scenario body's `\n\n` matches what go-github encodes. Correct.
- `NewReplay`: binding a placeholder in a query value, in a body, and in an empty `Err`. Correct.
- `Replay.Client`: base URL root. Correct.
- `Replay.RoundTrip`: two branches.
  - Recorded `Status`/`Header`/`Response`: correct.
  - Recorded `Err`: **wrong** (F4).
- `Replay.answer`: five cases, all correct.
  - read, read, change, read.
  - A read out of recorded order.
  - A read again after a change with no read recorded since (refused).
  - A change whose body differs (refused, then listed by `Unanswered`).
  - Two reads with different answers between changes.
- `Remaining`: before and after the one change. Correct.
- `readBody`: a nil body (go-github's GET), and a PATCH with `GetBody` re-read by authRT's 401 replay. Correct.
- `Recorder.RoundTrip`: three paths.
  - Transport error: kept, correct.
  - Body read error: **wrong** (F8).
  - authRT 401-then-replay: **wrong** (F7).
- `Recorder.Recording`: APIVersion is read through header canonicalisation (`X-Github-Api-Version`). Correct.
- `editPullRequest`: three cases.
  - Every step succeeds: correct.
  - The first `Status` fails: **wrong** (F1).
  - A cancelled or expired context, or the process killed mid-run: **wrong** (F1).
- `TestRecordings_RealGitHub`: two cases.
  - `-ghrec.write` with a run where a step failed: **wrong** (F2).
  - A repo flag with no `/`: Fatalf, correct.
- `TestRecordings_Replay` / `TestRecorderAndReplay_BindTheTestsOwnValues`: run step by step. They behave as written.

## Findings

- **F1 — BLOCKING, design**: `internal/testkit/ghrec/scenarios_test.go:918-927` (`editPullRequest`). The pull request's own title and body are not reliably restored.
  - `Status` returns `Status{}` on any failure. That includes a failed reviews page after the GET succeeded (`internal/pullrequest/client.go` `Status`, the `ListReviews` error branch).
  - The scenario still sets its own text, then "restores" `before.Title`/`before.Body`, which are `""`/`""`.
  - GitHub then either refuses the blank title, leaving the scenario text on the real PR, or wipes the body.
  - The restore also runs on the same `ctx` and outside any `t.Cleanup`. A cancelled or expired context, or the process being killed, leaves the scenario text on the real PR.
  - Evidence: `scenarios_test.go:921-926`. go-github `pulls.go:371-374` sends `Title`/`Body` pointers as given.
- **F2 — MEDIUM, design**: `internal/testkit/ghrec/recordings_realgithub_test.go:665-669`. `-ghrec.write` saves whatever the run produced: failed steps, a failed restore, every error reading.
  - It never checks the readings' `Err` fields or whether the restore succeeded.
  - So a partial or failed run becomes the committed recording, and `TestRecordings_Replay` then pins that failure as expected behaviour.
- **F3 — MEDIUM, design**: `internal/testkit/ghrec/ghrec.go:278-287, 297-310` with `record.go:595-597`. Any error reading fails to replay under other bindings when it names a value under 6 bytes.
  - Short values are placeheld only in path segments, never in error texts.
  - go-github's error text holds the full URL (`github.go:1170`, `"%v %v: %d ..."` with the request URL), e.g. `PATCH {api}repos/o/r/pulls/42: 422 ...`.
  - pullrequest also wraps errors with `#%d` and the branch name.
  - So the number, a short owner/repo/base, or `main` stays literal in recorded readings. `TestRecordings_Replay` binds number `7`, so the readings differ (`recordings_test.go:721`).
  - Recorded failures cannot replay, though the package doc claims a replay answers recorded failures.
- **F4 — MEDIUM, design**: `internal/testkit/ghrec/ghrec.go:427-429`. A recorded transport failure replays under a different error text.
  - The recorder keeps the bare transport error, e.g. `dial tcp: lookup ...`, and the client's reading reads `Get "{api}...": dial tcp: ...`.
  - The replay returns `ghrec: recorded failure: &lt;text&gt;`, which `http.Client` wraps as `Get "http://ghrec.invalid/...": ghrec: recorded failure: dial tcp: ...`.
  - The extra prefix fails the readings comparison for every recording holding a transport failure. A recorded context deadline also differs, since `bareDo` returns `ctx.Err()` only while the context is done (`github.go` `bareDo`).
- **F5 — LOW, design**: `internal/testkit/ghrec/ghrec.go:297-310`. A base branch under 6 bytes that contains a slash (`rel/1`) is never placeheld.
  - go-github does not escape it (`repos_rules.go:42`), so it spans two segments.
  - The replay then binds nothing, and the client's `/rules/branches/replay-base` request goes unanswered.
- **F6 — LOW, design**: `internal/testkit/ghrec/ghrec.go:264-276, 301-306`. When owner == repo (e.g. `octocat/octocat`), both segments become `{owner}`.
  - `longestFirst` ties by name and `{owner}` sorts first.
  - Replayed with distinct owner and repo values, every path misses.
- **F7 — LOW, design**: `internal/testkit/ghrec/record.go:532-562` with `githubclient/transport.go` `authenticate`. A stale cached token produces a recording that cannot replay.
  - authRT gets a 401, invalidates the cache and resends, so the recorder keeps both a 401 and a 200 exchange.
  - The replay client has no authRT, sends once, and takes the first match, the 401. Its readings differ from the recorded 200.
- **F8 — LOW, design**: `internal/testkit/ghrec/record.go:544-548`. When reading the answer's body fails, `RoundTrip` returns an error without keeping the exchange.
  - The client saw a failure the recording does not hold, so the replay refuses that request instead of replaying the failure.
- **F9 — LOW, design**: `internal/testkit/ghrec/ghrec.go:71` (`keptHeaders`). Dropping `Location` and the `X-Ratelimit-*`/`Retry-After` headers makes the replay answer what GitHub never answered.
  - A recorded redirect, from a renamed repo, replays as a `RedirectionError` instead of the followed 200 (`github.go` `CheckResponse`).
  - A recorded rate-limit 403 replays as a plain `ErrorResponse`, because the check needs `X-Ratelimit-Remaining: 0`.

Tool call: read go-github `PullRequestsService.Edit`, `ErrorResponse.Error` and `RedirectionError` construction. My context lacked the Edit body shape and the error-text format the readings carry.
