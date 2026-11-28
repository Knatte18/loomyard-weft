```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds, I name the test row that would fail if it broke, or report none.

**Per behaviour: the test that pins it, or none**

1. The Recorder keeps method, path, query, request body, status and response, and drops headers outside `keptHeaders`: pinned by `TestRecorderAndReplay_BindTheTestsOwnValues` (the `wantRec` diff; `X-Dropped` is dropped, `Content-Type` kept).
2. The Recorder keeps the `Link` header: none. The fake answers carry no `Link`.
3. The Recorder turns a transport failure into `Exchange.Err`: none.
4. The Recorder takes `Source.APIVersion` from the request's `X-GitHub-Api-Version`: none. `wantRec` expects it empty and no request sets it.
5. Placeholding a short value only where it is a whole path segment (`{number}` = `7`): pinned by `TestRecorderAndReplay_BindTheTestsOwnValues`.
6. Placeholding a value of six bytes or more as a substring in path, query, body, response and readings, and `{api}` in responses: pinned by the same test.
7. Placeholding in `Exchange.Err` and in a reading's `Err`: none.
8. `longestFirst` ordering, where one bound value sits inside another: none. The test binds only one value of six bytes or more.
9. The `asJSONString` escape form, for a bound value whose JSON form differs from its raw text (a quote, backslash or newline inside the value): none. `recorded-org` escapes to itself. In production `{body}` holds `\n\n`.
10. `Save` and `Load` round trip: pinned by `TestRecorderAndReplay_BindTheTestsOwnValues` (`Load` diffed against `wantRec`).
11. `NewReplay` binding path, query, body, response and readings: pinned by the same test (`firstRead`, `lastRead`, `Readings()` diff).
12. `NewReplay` binding `Exchange.Err`: none.
13. `answer`: first read, a repeated read before the change, a change matched by decoded JSON body, a refused change body, reads after the change, an unrecorded read refused with its text, `Unanswered()` and `Remaining()` before and after. All pinned by the same test.
14. `answer` with reads taken out of their recorded order inside one window between changes: none.
15. `answer` with two or more recorded changes taken in order, and a repeated identical change: none. The test records one change.
16. `RoundTrip` returning a recorded failure (`answer.Err` to error): none.
17. `RoundTrip` setting the recorded headers on the replayed response: none. No assertion reads a replayed header.
18. `Replay.Client()`, the go-github client with `BaseURL` at the replay root: none.
19. `Names()` and `Embedded()`, including `Embedded`'s missing-name error: none in effect. `TestRecordings_Replay` loops over `Names()`, which returns nothing today, so its body never runs.
20. `NewReading` with an error, and with a nil value: none. Only the value case appears, as a literal reading in the test.
21. The `editPullRequest` scenario and `scenarioBindings` over a real `pullrequest.Client` (go-github decoding over the replay, paging, the rules 403 path): none at tier0. Only the tier3 test and the zero-subtest replay test reach them.
22. Compare and write modes of `TestRecordings_RealGitHub`: tier3 by hand only, which the decision record licenses. No gate pins them.
23. The `docs/overview.md`, `internal/pullrequest/doc.go` and `testdata/README.md` prose: exempt.

**Findings**

1. **MEDIUM · design · `internal/testkit/ghrec/recordings_test.go:22`.** `TestRecordings_Replay` checks nothing today. It ranges over `ghrec.Names()`, and with only `testdata/README.md` embedded it runs zero subtests and passes. So `Replay.Client()`, `Embedded`, `Names`, `NewReading`'s error case and the scenario over a real `pullrequest.Client` have no failing row at any gate.
   - Evidence: `recordings_test.go:25` (`for _, name := range ghrec.Names()`), the testdata diff (README only), `ghrec.go:224`.
   - `Client()` (`ghrec.go:376`) could be pinned without a GitHub recording: send through `replay.Client()` in the opaque-exchange style the existing test uses.

2. **MEDIUM · design · `internal/testkit/ghrec/record.go:43`.** A recorded transport failure has no test on either side. Recording `Exchange.Err` (`record.go:43`), placeholding it (`record.go` in `Recording()`, `placeholdText(exchange.Err)`), binding it (`ghrec.go:365`) and replaying it as `ghrec: recorded failure: …` (`ghrec.go:421`) are all uncovered. The stand-in rule's "A failure it answers is a recorded failure" depends on this path.
   - Evidence: `record.go:43`, `ghrec.go:365` and `ghrec.go:421`. The test's `roundTripFunc` never returns an error.

3. **MEDIUM · design · `internal/testkit/ghrec/ghrec.go:66`.** No test keeps or replays the `Link` header. go-github's paging reads it (`populatePageValues`), and `Status`, `RequiresPullRequest` and `RequiredChecks` page through `resp.NextPage`. Nothing asserts that the replayed response carries recorded headers (`ghrec.go:424`).
   - Evidence: `ghrec.go:66` (`keptHeaders`), `record.go:56`, `ghrec.go:424`. The test's fake sets only `Content-Type` and `X-Dropped`, and no assertion reads a replayed header.

4. **MEDIUM · design · `internal/testkit/ghrec/ghrec.go:258`.** The placeholder ordering and escape forms the package doc promises are unpinned:
   - `longestFirst`, a value inside another bound value;
   - `asJSONString` for a value whose JSON form differs from its text, which is the `{body}` case, since `scenarioBody` holds `\n\n`;
   - `Err` text placeholding and binding.

   The test binds one long value, `recorded-org`, that escapes to itself.
   - Evidence: `ghrec.go:258`, `ghrec.go:333`, `scenarios_test.go` (`scenarioBody`), and the bindings in `recordings_test.go` (`{"{owner}": "recorded-org", "{number}": "7"}`).

5. **LOW · design · `internal/testkit/ghrec/recordings_test.go:83`.** `answer`'s change ordering is pinned with only one recorded change. Taking two changes in recorded order, a repeated identical change, and reads matched out of order inside one window have no row. `_lym/landing/summary.md` says the test pins "change order".
   - Evidence: the three calls in `TestRecorderAndReplay_BindTheTestsOwnValues` (GET, PATCH, GET); `ghrec.go` `answer`, the forward loop and the backward loop.

6. **LOW · design · `internal/testkit/ghrec/record.go:72`.** `Source.APIVersion` taken from the request header has no row. `wantRec.Source.APIVersion` is empty and no request sends `X-GitHub-Api-Version`.
   - Evidence: `record.go:72`, and the `wantRec` `Source` literal in `recordings_test.go`.

I ruled out tautological, duplicate and static-prose tests.

Tool calls: none. Line numbers are derived from the diff hunk offsets already in context.
