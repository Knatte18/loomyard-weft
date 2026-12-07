```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens. For each function and branch the diff adds or changes, I traced one concrete case.

**Functions and branches traced**

- `CallWaitsIn` with an empty strand: returns nil before any read. Correct.
- `CallWaitsIn` with no detach directory: `filepath.Glob` returns nil and no error, so the reader returns nil. Correct.
- `CallWaitsIn` where the glob also matches key-directory files (`lock`, `current.json`, `current.json.lock`): `callSpan` stats `&lt;file&gt;/exit` and gets ENOTDIR. The request read then fails, so no span. Correct.
- `CallWaitsIn` sort: the result is ordered by start. `pauserecord.Excluded` sorts again anyway. Correct.
- `callSpan` with the exit mtime equal to `from`: `!After(from)` skips it, and the interval would clip to zero anyway. Correct.
- `callSpan` where the request is missing, undecodable, or has another strand or no strand (older front): reports false. Correct.
- `callSpan` where the request stat fails after the read (directory removed between them): reports false, so this tick's total shrinks. This needs a 14-day-old directory that overlaps the window, which cannot happen for a run measured in hours. Correct in practice.
- `callSpan` with an exit present: End is the exit mtime. Both files are written once through `fsx.AtomicWriteBytes` (detachfront.go:826, detachrun.go:232), so no torn reads. Correct.
- `callSpan` with no exit and no lease: no span. Correct. `writeNewRun` writes the lease before `current.json`.
- `callSpan` with no exit and the lease after `to`: End = `to`. Correct.
- `callSpan` with no exit and a lapsed lease: End = lease. The runner reads its lease every second (detachrun.go:77, :439) and abandons. Its exit lands about 1 s after the lapse, so the span grows by about a second when the exit appears. Correct.
- `callSpan` after a failed launch: `failStart` calls `expireLease(now)` (detachfront.go:885), so the span ends about 1 s before the failure. That is at most a ~1 s shrink against an earlier tick that counted up to `now`. Negligible, correct.
- `callSpan` for a superseded run: `expireLease` moves the lease to now−1s and the runner then writes its exit. The total can drop by under 1 s at most. Correct.
- `callSpan` for a run another strand joined: the joiner's `writeLease` (detachfront.go:606) pushes the shared lease out. The starter's span therefore keeps counting while the starter may have stopped polling. **Incorrect**, see finding 1.
- `gateWaitSpans` with no reader (`gateWaits` nil): returns nil and leaves behaviour as before. Correct.
- `gateWaitSpans` locking: it takes `recordMu` to read `StrandName`. `observePause` calls it after `run.recordMu.Unlock()` (wait.go:534–535), so there is no re-entrant lock. Correct.
- `gateWaitSpans` with an empty `StrandName` (older record, untracked strand): the reader returns nil and nothing is excluded. Correct, if conservative.
- `observePause` delta: `excluded` is recomputed from the union over [createdAt, now] each tick and applied as `excluded − deadlineExcluded`. Every input to the reader only grows, apart from the sub-second shrinks above. Spans that overlap sleeps or pauses are counted once by the union in `pauserecord.Excluded`. Correct.
- Clock domains: `realClock.Now()` is wall time (wait.go:154) and file mtimes are wall time, so comparing them is valid. Correct.
- `Attach`: a fresh `createdAt` and `deadlineExcluded` of zero. A call that began before the attach is clipped to `createdAt` by `Excluded`. Correct.
- `writeNewRun` adds `Strand: f.call.strand`, which comes from `os.Getenv(agentname.StrandNameEnv)`, the value reed exports as the strand's name (panebin.go `nameExports`). Correct.
- `SetGateWaits` wiring call sites (loom, webster): plain setter, nothing to trace. Correct.

**Findings**

1. **LOW, design, `internal/gatecli/detachspans.go:71-75` (`callSpan`, the no-exit branch).**
   Another strand that joins a run can keep the starter's span open after the starter has stopped waiting.
   The lease is shared by every caller of the run: `startOrJoin` renews it on a join for any strand (detachfront.go:606), and `writeLease` keeps the latest deadline (detachrun.go:152–158).
   `callSpan` bounds a run with no exit by that shared lease. So when strand A starts a run, gets "the run goes on" and moves on to other work, and strand B keeps joining, A's span runs until the exit.
   A's deadline then moves out for time A spent working, not waiting.
   This contradicts the doc's claim that "a call its caller stopped polling stops counting once its lease lapses" (detachspans.go:19–20, summary.md:14–15).
   Fixer strands are keyed apart (`callKeyDir`, detachfront.go:339–345), so this needs two non-fixer strands making the same call in the same worktree, which is rare. Hence LOW.

Tool calls:
1. `state.UpdateJSON`/`WriteJSON` atomicity, the writers of `request.json`, and the production `realClock`: needed to rule out torn reads and a clock-domain mismatch, which the manifest did not cover.
2. The runner's lease read period and abandon path, plus `pauserecord.Excluded`: needed to bound how long a call runs past its lease and how the union clips, which the manifest did not hold.
3. `front.failStart`: needed to see whether a failed launch ends the span, which the manifest did not show.

I created no throwaway repositories.
