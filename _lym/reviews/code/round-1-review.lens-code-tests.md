```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff pins or changes, find the test row that fails when that behaviour breaks.

**Behaviour → the row that pins it**

1. **A held call's caller deadline moves later by the held time.** Pinned by "a call whose deadline passed during the hold goes out with it moved by the hold". It asserts the exact value `callerDeadline+heldFor`. Without the move, the sent deadline equals `callerDeadline` and `err` is DeadlineExceeded.
2. **The move still applies when the deadline passed during the hold.** Pinned by the same row for the early-return filter at `transport.go:73`. If that filter is widened to any error, the row fails deterministically. It does not reliably pin the `Canceled` filter in the AfterFunc at `transport.go:84-88`. Finding 1 explains why.
3. **A held call with no caller deadline goes out.** Pinned by "a held call's client timeout runs from the release", which asserts `err == nil`.
4. **A held call's client timeout runs from the release.** Partly pinned by "a held call's client timeout runs from the release". It catches a dropped timeout, because a zero `sent` fails, and it catches a timeout set before the hold. It does not catch one that is too long. Finding 2 covers this.
5. **An unheld call keeps its caller deadline.** Pinned by "an unheld call keeps its deadline", which asserts `sent == callerDeadline`. Any extension, or dropping the caller's context, fails it.
6. **A call admitted before the pause is not held.** Pinned by "a call admitted before the pause is neither held nor extended". A wait after admission would make `neverSleeps` loop forever, so the test hangs instead of failing cleanly.
7. **A call admitted before the pause is not extended.** No row tells this apart from item 5. Finding 3 covers this.
8. **A cancel during the hold sends nothing and returns Canceled.** Pinned by "cancelled during the hold sends nothing". This is unchanged in substance from the base.
9. **A cancel after the release ends the call.** Pinned by "cancelled after release ends the call". If the AfterFunc stopped cancelling, the call would end with DeadlineExceeded after about 2 minutes, and the row would fail.

**Findings**

1. MEDIUM, class design. `internal/githubclient/githubclient_test.go:756-767`.
   - Summary: "the caller's deadline passing doesn't end a held call" is now checked only by a race. Before this change it was checked deterministically.
   - Evidence: `requestContext` registers `context.AfterFunc(caller, …)` on a caller that is already done (`transport.go:84`). The function runs at once on its own goroutine and cancels only when `caller.Err()` is Canceled.
     - If that filter is dropped, `cancelHeld` races the request. The new row's handler answers at once (`answerAtOnce`, `githubclient_test.go:760`), so a request that finishes before the AfterFunc goroutine runs passes.
     - The removed base subtest held the request in the handler until its context ended (`blockUntilGone`) and expected DeadlineExceeded. That made the same mutation fail every time with Canceled.
     - No other test touches `requestContext` or AfterFunc. A grep of the `githubclient` and `pauserecord` tests found nothing.
   - Fix: give the first row, or a sibling row, a handler that blocks on `r.Context().Done()` against a bound under the test's control, then assert the request context was not cancelled. Any timeout in that check can only hide a mutation, never fail correct code.
2. MEDIUM, class design. `internal/githubclient/githubclient_test.go:774-776`.
   - Summary: "a held call's client timeout runs from the release" checks the sent deadline from below only. A timeout that runs longer than the client timeout passes.
   - Evidence: the only check is `got.sent.Before(released+transportTimeout)`. If the code added the held time on top of the client timeout, the sent deadline would be about the release plus 1h plus 1min, and the row would still pass.
   - Fix: also record the time after `Do` returns and assert that `sent` is no later than that time plus `transportTimeout`.
3. LOW, class design. `internal/githubclient/githubclient_test.go:789-799`.
   - Summary: "a call admitted before the pause is neither held nor extended" no longer checks "not extended" in a way that differs from "an unheld call keeps its deadline".
   - Evidence: `recordDeadline` records `sent` before the server handler runs `e.setLive(true)`, so the pause starts after every value the row asserts was captured. Its `sent == callerDeadline` assertion is the same as the one at lines 784-786.
   - Fix: give the "extended" half an outcome observed after the pause starts, such as the request context's deadline read inside the handler, or narrow the row's name to "not held".

Tool calls:
- grep for `requestContext`, `WithoutCancel` and `AfterFunc` in the `githubclient` and `pauserecord` tests. My context did not show whether any other test pins the AfterFunc `Canceled` filter.
