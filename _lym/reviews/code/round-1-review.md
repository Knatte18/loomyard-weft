---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/githubclient/githubclient_test.go:756
    summary: The fold of the deleted late-cancel subtest leaves the rule that a caller deadline passing does not cancel a held call checked only by a race, so the change description's claim that the folded subtest pinned the same rule holds only most of the time.
    fix: "In TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease, add a subtest \"a held call whose caller deadline passed during the hold is ended only by the moved deadline\" that runs inside synctest.Test from testing/synctest (go.mod declares go 1.26; internal/loomcli/validateprogress_test.go already uses it). Inside the bubble: create the pause record live, install a pauserecord.Gate whose Sleep seam waits on the caller's Done and then lifts the pause (the Now seam may stay or go, since time.Now is fake in the bubble), create the caller with context.WithTimeout(t.Context(), time.Millisecond), and send through &authRT{transport: roundTripFunc(func(req *http.Request) (*http.Response, error) { <-req.Context().Done(); return nil, req.Context().Err() }), timeout: time.Hour}, with no httptest server. Assert errors.Is(err, context.DeadlineExceeded) and not context.Canceled: with transport.go:84-88's Canceled filter dropped, the AfterFunc cancels the held context before the fake clock reaches the moved deadline, so the subtest fails every run. Then update the test's doc comment to state that a held call whose own deadline passed during the hold is ended only by the moved deadline, and correct the first Design decisions bullet in _lym/landing/summary.md so it names the new subtest as the one pinning that rule. Unverified: that pauserecord.Update and Network's marker writes run inside a synctest bubble without a lock wait that never becomes durably blocked; I did not read pauserecord's lock code. Unverified, as for any fix that moves an assertion: that the new subtest fails once the filter at transport.go:85 is removed; run that mutation once."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/githubclient/githubclient_test.go:774
    summary: The subtest on a held call's client timeout running from the release bounds the sent deadline from below only, so a client timeout that also takes the hold, or runs longer than an hour, passes.
    fix: "In run (githubclient_test.go:740-751), record returned := time.Now() right after the Do call and return it in a new result field returned. In the subtest at :769-777, after the existing lower-bound check, add: if latest := got.returned.Add(transportTimeout); got.sent.After(latest) { t.Errorf(\"request deadline = %v; want no later than the call's return plus the client timeout, %v\", got.sent, latest) }. Both values carry monotonic readings, so the bound is causal and no load can break it. Unverified: that the check fails once transport.go:96 applies rt.timeout+held; run that mutation once."
---

### [MEDIUM] The deadline-passed-during-the-hold rule is now pinned only by a race

**Location:** `internal/githubclient/githubclient_test.go:756-767`; the rule lives at `internal/githubclient/transport.go:84-88`.

**Issue:** `requestContext` registers `context.AfterFunc(caller, …)`, which cancels the held context only when the caller ended with `context.Canceled`.
In the first subtest the caller has already ended with `DeadlineExceeded`, so the AfterFunc starts at once on its own goroutine.
With the `Canceled` filter removed, that goroutine races the loopback round trip, and the handler `answerAtOnce` lets the round trip finish first whenever the goroutine is scheduled late.
The deleted subtest's handler blocked on `<-r.Context().Done()` and required `DeadlineExceeded`, so the same mutation failed it every run.
The Loosened-Check trailer on `052d388ba` names this removal and a cause, so the rubric's trailer rule is met.
What fails is the claim in `e82c09100`'s message and in `_lym/landing/summary.md` that the folded subtest "pins the same rule": it pins the rule most of the time, and a test that catches a regression most of the time is a weaker test than the one it replaced.
The code-tests lens raised the same defect.

### [LOW] The client-timeout-from-release check has no upper bound

**Location:** `internal/githubclient/githubclient_test.go:769-777`.

**Issue:** The subtest asserts only `sent >= released + transportTimeout`.
It catches a timeout applied before the hold and a dropped timeout, since a zero deadline fails.
It passes a timeout that also takes the held time, `release + 1h + 1m`, and any timeout over an hour.
The base subtest checked this rule from one side too, so this is no loosening, but the new subtest's name claims the timeout runs from the release, and a causal upper bound costs one line.
The code-tests lens raised it at MEDIUM; LOW holds because the regression most likely here, the timeout running from entry, is caught.

## Rejected

- Lens code-correctness finding 2 and lens code-tests finding 3, that "a call admitted before the pause is neither held nor extended" no longer checks "not extended": a context's deadline cannot be moved once set, so any implementation that extended the call after admission would have to send it under a context without the caller's deadline, and `sent == callerDeadline` would then fail. The exact check pins the rule.
- The replaced `DeadlineExceeded` assertions of the two unheld subtests, which no Loosened-Check trailer names: the base check passed whichever 50 ms bound ended the call, the caller's or the client timeout; the exact `sent == callerDeadline` check rejects every implementation the base rejected and also one that swaps the caller's deadline for the client timeout. It is no looser, so no trailer is owed.
- The Loosened-Check trailers' figures ("ended after 0.25 s with hits = 0"): they quote the failing verify run's output, which the subtest's own failure message format bears out (`err = …, hits = …`), and the cause they give is a measurement of that run, not "flaky". No file in the tree holds that log, so the figure cannot be re-checked, which the rubric does not require.
- "cancelled after release ends the call" blocking for long: a regression that ignored the cancel ends at the moved deadline, about two minutes in, with `DeadlineExceeded`, so the subtest still tells cancellation apart, and correct code ends at once. No state is shared across goroutines without an atomic or a happens-before edge: `released`, `caller` and `sent` are written and read on the `Do` goroutine, and `clockMoved` is atomic.
- The change description's Merge danger, `two-way` and `githubclient`: the diff changes one test file and no record, config, data or outward push, so both calls hold.
