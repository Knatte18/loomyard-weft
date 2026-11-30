```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and subtest the diff adds or changes through one concrete input.

**List**

- `roundTripFunc.RoundTrip`. Case: the recording function is handed a request. It returns the function's result unchanged. Correct.
- `run` with `callerTimeout == 0`. Case: zero. `ctx` is a `WithCancel` context, `callerDeadline` is zero and `cancel` is deferred. Correct.
- `run` with `callerTimeout > 0`. Case: 1 ms. The first `WithCancel` context is overwritten without its cancel being called. It ends only when `t.Context` ends, which is harmless, and `go vet` is clean. Correct.
- `e.release` and the gate's `Now` seam. Case: `Network` calls `entered = now()` with `clockMoved` false, so `entered` is `clockStart`. The sleep seam runs `release` in the RoundTrip goroutine, since `Client.Do`, `Network` and `WaitUncovered` run synchronously. `held = now() - entered` is exactly `heldFor`. `e.released` is written and read in that one goroutine, so there is no race. Correct.
- `recordDeadline`. Case: a single send. `sent` is written in the test goroutine before `Do` returns, so there is no race. Correct.
- Subtest "deadline passed during the hold". Case: a 1 ms caller and a sleep seam that blocks until the caller is done.
  - `requestContext` sees `DeadlineExceeded`, which is not `Canceled`. It moves the deadline to `callerDeadline + 1m`, and the hour timeout leaves it as the earlier bound.
  - `sent.Equal(callerDeadline + heldFor)` holds, with the monotonic readings carried on both sides.
  - Correct for the correct implementation, but it detects the folded rule only by a race (finding 1).
- Subtest "client timeout runs from the release". Case: a caller with no deadline and an immediate release. `sent` is the post-release `now + 1h`, which is at least `released + 1h`, so it passes. An implementation that starts the timeout at entry gives `entered + 1h`, which is earlier, and fails. The bound is one-sided (finding 3).
- Subtest "unheld call keeps its deadline". Case: a 1-minute caller and no live entry. `held` is 0. The `WithTimeout(caller, 1h)` deadline collapses to the caller's, so `sent == callerDeadline`. Correct.
- Subtest "admitted before the pause". Case: the same as the unheld subtest, except that the handler sets the record live. `sent` was recorded before the handler ran, so nothing it does can change an assertion (finding 2).
- Subtest "cancelled during the hold". Case: `cancel`, then `release`. `requestContext` returns `Canceled` before any send, the error matches through `url.Error`, and `hits` is 0. Correct.
- Subtest "cancelled after release". Case: the handler cancels the caller, the `AfterFunc` runs `cancelHeld`, the transport returns `Canceled`, and the handler unblocks when the connection closes. Correct. A broken implementation without the cancel link would hang for about 2 minutes (1-minute caller plus 1-minute hold) before failing, not for an hour.

**Findings**

1. MEDIUM, class `design`.
   - Location: `internal/githubclient/githubclient_test.go:756-767`, the first subtest. It stands in for the deleted "cancelled after its own deadline passed during the hold waits for the moved deadline".
   - Summary: the fold turns a deterministic check into a race.
     - The rule is `requestContext`'s `errors.Is(caller.Err(), context.Canceled)` check inside its `AfterFunc` (`internal/githubclient/transport.go:84-88`).
     - If the implementation dropped that check and cancelled on any caller end, the `AfterFunc` would still run at once in its own goroutine, because the caller is already done.
     - The base subtest's handler blocked on `<-r.Context().Done()`, so that cancel always landed before the call finished: a deterministic failure.
     - The new subtest answers at once (`answerAtOnce`). A loaded machine can finish the loopback round trip, and `run` closes the body, before the `AfterFunc` goroutine is scheduled. The broken implementation then passes.
     - So the commit message's claim that the subtest "pins the same rule" holds only most of the time.
   - Evidence: `githubclient_test.go:757-760` (`answerAtOnce`), the base handler `blockUntilGone` in `git show 1e68c514c` of the same test, and `transport.go:84-88`.

2. MEDIUM, class `design`.
   - Location: `internal/githubclient/githubclient_test.go:789-799`, "a call admitted before the pause is neither held nor extended".
   - Summary: the "extended" half no longer checks anything this subtest's setup decides.
     - `recordDeadline` stores `sent` when the inner transport is called, which is before the handler runs `e.setLive(true)`.
     - The assertion therefore reads a value fixed before the pause begins, and it cannot fail differently from "an unheld call keeps its deadline" (`:779-787`).
     - An implementation that extended an in-flight call once a pause began would pass.
     - The base version did observe the outcome after the pause began: its handler slept past the deadline, and the subtest required `DeadlineExceeded`.
   - Evidence: `githubclient_test.go:724-727` and `:790-792`.

3. LOW, class `design`.
   - Location: `internal/githubclient/githubclient_test.go:774`.
   - Summary: the client-timeout check bounds `sent` from below only.
     - An implementation that adds the hold to the client timeout, giving `now + 1h + 1m` after the release, passes. So does one that applies any timeout longer than an hour.
     - "Runs from the release" is checked only as "no earlier than".
     - An upper bound of `time.Now()` after `Do` returns, plus `transportTimeout`, would close it without a race.
   - Evidence: `githubclient_test.go:769-777` and `transport.go:94-96`.

**Tool calls**

- `go vet ./internal/githubclient`: to check whether the `cancel` overwritten in `run` (`:729-733`) trips `lostcancel`. My context had no vet result.
