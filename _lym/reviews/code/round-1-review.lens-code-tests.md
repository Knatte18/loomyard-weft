```yaml
lens: code-tests
outcome: reported
```

## Lens code-tests: what pins each behaviour the diff adds or changes

| Behaviour | Test that would fail if it broke |
|---|---|
| The recorder drops a 401 when the same request follows it | `TestRecorder_DropsA401OnlyWhenTheSameRequestFollows/ARetried401IsDropped` |
| The recorder keeps a 401 when another request, or nothing, follows it | `.../A401AnotherRequestFollowsIsKept` and `.../A401NothingFollowsIsKept` |
| A failed body read is recorded as the bare cause and replayed with the client's text, bound to the replay's API root | `TestReplay_FailsWithTheTextTheClientReadWhenRecorded/FailedBodyRead` |
| A transport failure is recorded bare and replayed with the text the client read | Already pinned at the review base by `TestRecorderAndReplay_BindTheTestsOwnValues`; the new `TransportFailure` row repeats it (finding 1) |
| Location, rate-limit, Retry-After and OTP headers are kept; other headers are dropped; go-github follows the replayed redirect and reads the rate | `TestRecorderAndReplay_KeepTheHeadersGoGithubReads` (exact header maps, redirect target, `resp.Rate`, Retry-After, OTP) |
| The `pull-request-edit` recording replays over a real `pullrequest.Client` under other bindings, with every recorded change made | `TestRecordings_Replay/pull-request-edit` (`replayScenario` checks Readings, Unanswered and Remaining) |
| The mail rows reach GitHub only through the recording; an unanswered request fails the row even when the row swallows the error | The `Unanswered` cleanup in `prReviewMailDeps`, plus the existing assertions of `TestPRReviewGateFailureMail` |
| The mail row edits with the change description's text, and only once | A different text or a second PATCH finds no answer, so the `Unanswered` cleanup fails. A row that skips the edit fails nothing here, because the mail test never checks `Remaining`. The entry edit is already pinned in landingshed's own tests (`prreview_test.go:322,328`, `prreview_wait_test.go:1040`), so this is no gap. |
| `loom-landing.md` row | Static prose, exempt |

## Findings

1. **LOW · design** — `internal/testkit/ghrec/recordings_test.go`, the `TransportFailure` row of `TestReplay_FailsWithTheTextTheClientReadWhenRecorded` (about lines 388–395).
   - **Summary:** the row repeats coverage that `TestRecorderAndReplay_BindTheTestsOwnValues` already held at the review base.
   - **Evidence:** that test has the recorder's transport failing with "connection reset by recorded peer" (`recordings_test.go:164-165`). It asserts the client's wrapped text (`:190`), the recorded bare `Err` with a placeholder path (`:222`), and the replayed text under the replay root, `Get "http://ghrec.invalid/x/test-org/12/fail": ...` (`:298-300`). It also checks that a reading's error text is placeheld and bound, through the `editFailure` reading (`:194`, `:319`).
   - **Rule:** PATTERN-test-speed says a test pins behaviour no other test covers.
   - **Fix:** drop the `TransportFailure` row and keep `FailedBodyRead`.

Tool calls:
- grep of `internal/landingshed/prreview_test.go` and `prreview_wait_test.go` for Edit assertions. My context did not show whether landingshed's own tests pin the entry edit that the mail test leaves unchecked.
