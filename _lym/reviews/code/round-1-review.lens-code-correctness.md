```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over commit 6345f472d (`internal/gatefixer/await.go`, `await_test.go`, `doc.go`).

**Cases run, branch by branch**

- **`Await` poll loop, first error with the limit at 5** (`await.go:112-119`): `failures` becomes 1, which is below 5. It logs a Warn, sleeps one `pollTick` and polls again. Correct.
- **4 failures, then a live read, wait 0** (`await.go:112-124`): failures go 1→4 with 4 sleeps (now = t0+4s). The 5th poll succeeds, `failures = 0`, it is not terminal, and `Now().After(deadline=t0)` is true, so the loop breaks. It returns StatusRunning with no stop. Correct, and it matches row 1 (5 reads).
- **5 failures in a row** (`await.go:114-115`): the 5th failure gives `failures = 5 &gt;= 5`, so it returns `nil, err` with the last error. Nothing is stopped and the caller decides. Correct. The limit counts failed polls, not retries, which matches the doc ("once pollFailureLimit polls in a row failed").
- **Alternating fail/success before the deadline**: each success resets the count, so the fixer is never ended by failures and the wait ends at the deadline. Correct per "in a row".
- **Failures that straddle the deadline, then success** (`await.go:112-124`): the failure branch never checks the deadline. The first success past the deadline breaks with running. The worst overrun is 4 ticks plus each failing classify's own duration. Correct per the comment at `await.go:106-107`.
- **A failure that persists, ending through the limit** (reply stat EACCES, a corrupt events line under a non-SessionSignalParser engine, reed down): it errors on the 5th poll, after 4s on the fake clock or 4 real seconds. Before the fix it errored on the 1st. The outcome for callers is unchanged apart from the delay. Correct.
- **Failure in the reply stat while the strand is past timeout** (`await.go:72-76`): the timeout check is never reached, so the loop ends only through the limit, then the caller marks the fixer died, as before. Correct, with no inconsistent state.
- **A failed `newestTurnEnd` read inside `holdAtUsageLimit`** (`await.go:77-80`): it takes the same retry path as the other reads. Correct.
- **A terminal result after earlier failures** (`await.go:121-150`): `failures` resets, the loop breaks and the stop/reply/remove path runs as before. `EndedAt = now` includes the retry ticks. Correct.
- **`spawnedAt` parse and engine lookup errors** (`await.go:61-68`): these still return at once and are not retried. Correct; the unchanged `errorRows` still hold.
- **Test rows** (`await_test.go:314-352`): row 1 would fail on a deadline-respecting implementation, because that would return running after 1 read. Row 2 pins the error at exactly the 5th read. Both are deterministic on the fake clock. Correct.
- **Caller `gatecli` `awaitFixer`** (`detachfixer.go:54-67`): `ctx` is checked only between `Await` calls with `fixerWaitSlice = 1s`. While polls fail, one call can now block about 5s instead of about 1s. Behaviour is still correct, with a small cancellation delay (see F1).
- **Callers `rowWrap.wait`, weaver `awaitFixer` and `awaitFixerStrand`**: their wait slice (a minute, or the webster recovery budget) is stretched by at most about 4 ticks. Their error handling is unchanged. Correct.

**Findings**

- **F1 — LOW, design, `internal/gatefixer/await.go:112-119`.** A signal or a passed lease that cancels the detached runner's fix phase is seen up to about 4 extra seconds late. The failure branch ignores the wait's deadline, and `gatecli` `awaitFixer` checks `ctx` only between 1-second `Await` slices.
  - Evidence: `internal/gatecli/detachfixer.go:55-61`, `:35`, and `watchPhase` `closeWatch` waiting for `awaitFixer` to return (`detachfixer.go:178-185`, `:232-239`).
  - The phase still ends abandoned, and the fixer is still stopped correctly. The cost is latency only, bounded by `pollFailureLimit-1` ticks plus the classify durations.

No other wrong result, swallowed error or inconsistent failure state found. One adjacent gap outside this lens: no row has a success between failures, so the claimed reset of the count after a successful poll goes untested.

I made no tool calls and created no throwaway repository.
