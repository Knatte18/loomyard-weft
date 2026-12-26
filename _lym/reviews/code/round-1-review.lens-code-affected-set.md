```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List, per change**

1. **Wait after a kill at or past the deadline: `patience` becomes `fixtureProcessPatience`** (`smoke_helpers_test.go:448`, `:470`)
   - `copyHubTemplate` (`smoke_helpers_test.go:388`) and `registerHubServerTeardown` (`smoke_test.go:156`) already pass `fixtureProcessPatience`, so their behaviour is unchanged. Covered.
   - Row `APlainProcessAfterItsPatience` (100 ms) is the only caller whose wait changes. Its SIGKILL assertion still checks what its name says, and its 5 s select starts only after the cleanup returns. Covered.
   - Row `APusherAtOnce` passes the constant. Its `endsBeforePatience` check still compares against the same 10 s. Covered.
   - A pusher killed before the deadline (`:442-450`) gets no renewed wait. Not covered, see finding 1.

2. **Failure message now prints `fixtureProcessPatience`** (`:467`)
   - The callers and docs in the inherited search do not assert this text. Covered.
   - The paths that reach the message are the plain kill, a pusher killed at or past the deadline, and a pusher killed before it. The last is wrong, see finding 1.
   - The `t.Logf` at `:461` still prints `patience`. That is right for a first kill. For a process that appears after a kill it was already loose at the base, since the value was never that process's own running time. No finding.

3. **Meaning of `fixtureProcessPatience` and the doc comments**
   - The constant's new sentence and the helper's doc describe the deadline kill correctly. Covered.
   - `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:330-331` says the cleanup waits up to 10 s for processes to exit. That is still true, so the report needs no update. Covered.
   - `testmain.KillPushersOnCleanup` has its own `pusherPatience` and does not use this helper. Unaffected.

4. **PATTERN entries**
   - `PATTERN-child-processes`, `PATTERN-test-isolation`, `PATTERN-test-speed` and `PATTERN-daemon-wakeups` describe neither this helper nor its bound, so none goes stale. The 10 s is an upper bound that returns early, not a production duration a test waits out.
   - The directive declares no PATTERN changes. No stencil is touched.

5. **Commit message and trailers**
   - `Root-Cause:` names the defect the diff removes on the deadline-kill path. Covered.
   - `Loosened-Check:` names the one existing test whose limit changes. Covered.
   - The body says "After a kill the cleanup now waits up to fixtureProcessPatience, whatever patience the caller passes." That does not hold for a pusher killed before the deadline. Same root as finding 1.

**Findings**

1. **MEDIUM, design, `internal/loomcli/smoke_helpers_test.go:447`**
   - **Summary:** a pusher killed before the deadline keeps the old deadline, so it does not get its own bound, and the changed failure message then misstates how long it had.
   - **Case, traced by reading and not run:** with `patience` 100 ms, a pusher first seen and killed at 90 ms does not renew the deadline, because `time.Now().Before(deadline)` is true. If it is still in `/proc` at 100 ms, `killedAnother` stays false. The cleanup then fails with "still run 10s after they were killed", about 10 ms after the kill.
   - **With the 10 s callers:** a pusher that appears late in the first wait gets only the remainder, and the message again says 10 s. The same applies to a pusher that appears late in the wait after a kill.
   - **Reach:** the short wait predates the diff, and no current row pairs a pusher with a short patience. The Goal asks for a separate bound for the second wait, and the overstated figure at short patience is new in this diff.
   - **Evidence:** `smoke_helpers_test.go:442-450` (conditional renewal), `:465-468` (failure and message), and the commit body of `fc824689a`.

**Tool calls:** none. The inherited context held every caller, doc and pattern file this lens needed.
