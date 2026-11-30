---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/landingshed/finalize_gather.go#timeToFinalize
    summary: "A sibling at its Finalize row that has not joined the queue yet is still never waited for: timeToFinalize returns 0, false for at >= finalize, though Finalize.Call runs the owner checks, the lock-free merge and any conflict session (mergeUnlocked) before joinQueue, so it is the sibling nearest to joining; _lym/landing/summary.md still gives the false reason that such a run has either already joined or never joins"
    fix: "In internal/landingshed/finalize_gather.go#timeToFinalize, change the guard to `if at < 0 || finalize < 0 || at > finalize { return 0, false }`, and after the overdue check (`spent > medians[current]+window` returns 0, false) add `if at == finalize { return 0, true }` before the final return, so a run at Finalize with no entry is due at once and an overdue one is dropped as for any row; without that early return the sum over the empty Rows[at:finalize] minus min(spent, median) goes negative. Change timeToFinalize's doc comment to say it reports 0 for a run at Finalize and false only past Finalize. In internal/landingshed/finalize_gather_test.go#TestTimeToFinalize, change the AtFinalize row to want 0, true, and add a row AtFinalizeOverdue: Current Finalize, History [visit(\"Describe\", 0, 30*time.Minute)], wanting 0, false (30 minutes spent against a Finalize median of 0 plus the 10-minute window). In _lym/landing/summary.md, replace the bullet 'Runs at Finalize or past it are not waited for…' with one saying a run at Finalize that has not joined the queue is waited for as due now, since it joins once its lock-free merge ends, and a run past Finalize is not; a Finalize-row sibling that lands through GitHub never joins and is waited for until the overdue rule drops it or the window ends."
prior:
  - id: F1
    status: resolved
    answer: gatherBatch reads the own entry on each poll and returns on not found or an outcome; the StopsOnceOwnEntryHasAnOutcome row pins it.
  - id: F2
    status: resolved
    answer: timeToFinalize takes the window and drops a run whose time in its row exceeds the median plus the window; the doc comments, PATTERN-landing.md, template.yaml and the summary say so, and TestTimeToFinalize and the IgnoresOverdueRun row pin it.
  - id: F3
    status: open
    answer: Ruled in scope by the parent; the code and the summary's reason are unchanged, so it is carried as F1 with class design.
  - id: F4
    status: resolved
    answer: TestGatherRuns drives gatherRuns and readGatherRun over a hubforge hub, pinning every field and the left-out cases.
  - id: F5
    status: resolved
    answer: I accept the fixed-differently reason (envkit imports landingshed); TestFinalize_WaitsForItsBatchOnAFirstPassOnly pins the wait after the entry, before the parent-side merge, on a first pass only.
  - id: F6
    status: resolved
    answer: I accept the fixed-differently reason; the pause, failed pause read, missing and outcome own entry, failed reads and dead-entry rows are added, and the folded entry is covered through TestTimeToFinalize and TestRowMedians.
  - id: F7
    status: resolved
    answer: I accept the fixed-differently reason; rowVisit.length sums each entry's StartedAt to At, so gaps between and within folded calls are left out.
  - id: F8
    status: resolved
    answer: A failed PauseCovered read now returns stop("the pause record", err), which warns.
  - id: F9
    status: resolved
    answer: The role file and the four recipe Finalize comments name the wait.
  - id: F10
    status: resolved
    answer: PATTERN-daemon-wakeups.md lists the batch wait with its poll spacing and bound.
---

### [MEDIUM] A sibling at Finalize that has not joined the queue is still not waited for

**Location:** `internal/landingshed/finalize_gather.go#timeToFinalize`

**Issue:** This carries the prior F3, which the parent ruled in scope.
`timeToFinalize` still returns `0, false` when `at >= finalize`.
In `Finalize.Call` (`internal/landingshed/finalize.go:355-371`), `mergeUnlocked` runs before `joinQueue`.
It runs the owner checks, the lock-free merge and any conflict session, so a sibling can sit in its Finalize row with no queue entry for minutes.
That sibling is the one closest to joining, yet the wait ignores it.
When it is the only candidate, the caller goes to the lock alone, and the two runs gate separately.
The change description's design bullet still says such a run "either has already joined the queue, or lands through a pull request and never joins".
The order of steps in `Call` shows that is false.

## Focus verdicts

Every focus directive was driven.

- `gatherBatch` exits: the own entry is read on each poll, so another run's batch that lands it or marks it failed or conflict ends the wait within one poll (at most 30 s).
  Failed reads of the queue entry, the queue, the runs and the pause record all end through `stop`, with a Warn and nil, as the doc comment says.
  A pause ends the wait with nil.
  A `Sleep` error other than cancellation returns a `fail` ending, which the doc comment's "the ending of a cancelled wait" leaves unnamed; production `sleepContext` returns only `ctx.Err()`, so this is no defect.
- Overdue siblings: a sibling at PR-Review awaiting the operator, blocked on a slot or Drift-Await, or dead with status running is waited for only while its time in the row is within that row's median plus the window, and never past the caller's deadline.
  The doc comments, `PATTERN-landing.md`, `template.yaml` and the summary describe this, including that halts and pauses count.
- At-Finalize siblings: carried as F1 above.
- `rowVisits`/`rowMedians`: a visit's length sums each entry's StartedAt-to-At span, so gaps between entries and between folded calls are excluded, matching `HistoryEntry`'s "time no step ran". `rowEnteredAt` still counts gaps, which is documented.
- Tests: `TestGatherRuns`, `TestFinalize_WaitsForItsBatchOnAFirstPassOnly` and the `TestGatherBatch` rows each fail if their behaviour breaks.
  One gap remains, below the incremental round's BLOCKING bar so it is not raised: no test pins that the wait runs with the parent lock free, because the Finalize test's Sleep checks only that no parent-side merge has run yet.
- Contracts and patterns: the role file, the recipe comments and `PATTERN-daemon-wakeups.md` match the code's order and poll spacing.
  The wakeups background lists the batch wait under "Unbounded waits", although the wait has a deadline. That is a LOW wording mismatch, below the incremental bar.

`lym gate test ./internal/landingshed` passed at tier 0: 927 passed, 0 failed, 4 skipped.
