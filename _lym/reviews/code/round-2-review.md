---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "awaitParentBeforeLaunch clamps its deadline to the ctx deadline minus armRequeryWait and armScriptLockWait, skips the wait with the give-up log when no time is left, bounds the re-query by armRequeryWait, and wraps both ctx-ended errors with the failing step through %w, so errors.Is still matches context.DeadlineExceeded. A wait can no longer run into the verb's deadline and fail the arm."
  - id: F2
    status: resolved
    answer: "The give-up path now queries KWin again with after set to f.now(), so the shared query cache cannot hand back the pre-wait report. The stand-in reads that fresh snapshot. The row AParentThatNeverSettlesCountsFromAStandInReadAfterTheWait adds the parent's window during the wait and expects the arm on d3. A failed re-query while ctx lasts keeps the earlier snapshot and logs it. I accept the fixer's reason: a give-up path that could not fail before should not fail the arm now."
  - id: F3
    status: resolved
    answer: "Runner.Disarm returns ErrScriptMissedWindow, alone or joined with the unload error, when two isScriptLoaded reads one unloadPoll apart both answer true. Flow.disarm warns with the worktree and req.Title. The second read covers a script that is still unloading itself, which the DisarmOfAScriptThatUnloadedItselfIsNoMissedWindow rows pin with lingers 0 and 1. disarmUnlaunched in prelaunch.go stays silent for the bare sentinel and still warns for a joined unload failure."
---

No findings this round.
The three round 1 findings are resolved, and the changed hunks hold no BLOCKING defect.
`lym gate test ./internal/kwinplace` passed at tier0: 219 passed, 0 failed, 2 skipped.

## Focus verdicts

- **Budget and error wrapping in `awaitParentBeforeLaunch`.**
  The deadline stays inside the ctx budget.
  It reserves `armRequeryWait + armScriptLockWait` (6s) before the ctx deadline, and that reserve covers the script-lock waits of the follow-up `Query` and `Arm`.
  Every error the function returns says which step failed: the wait or the second query.
  Each wraps with `%w`.
  `awaitParent` returns `ctx.Err()` unwrapped, and `acquireWithin` and `call` return the context error through `%w`, so `errors.Is` matches the context error.
  Not a defect.
- **Snapshot freshness on the give-up path.**
  The give-up path and the settled path both run the same `f.Query(ctx, tilingOutput, f.now(), armRequeryWait)`.
  The give-up path's snapshot is therefore as fresh as the settled path's.
  Only the no-time-left branch and a failed second query reuse the snapshot from before the wait.
  In both, nothing newer was read.
  Not a defect.
- **Disarm's missed-window log and its tolerance of the script's self-unload.**
  `Flow.disarm` logs a Warn naming `worktree` and `title` when the script was still loaded.
  The check needs two "true" answers 250ms apart, and a failed read counts as not loaded.
  A script that unloads itself just after the window shows is therefore not reported.
  Not a defect.

## Notes below the incremental bar

In an incremental round, a new finding must be BLOCKING.
The two items below are not, so they are recorded here for the parent and the landing step rather than as findings.

- The 6s reserve leaves the pre-launch wait at most about 1s in production, which makes `armParentWait` (3s) unreachable.
  `ArmVerbBudget` is 7s (`internal/kwinplace/child.go`), and the clamped deadline is the budget's start plus 1s.
  The tiling-output read and the first query come out of that 1s.
  An entry that is still settling therefore waits far less than the 3s the constant states.
  The stand-in covers it, and the placement after launch moves the window when the plans differ.
  The reserve also counts only lock waits, not script run time such as the journal wait, so the doc comment's claim that the arm "still fit[s]" the time left is approximate.
  This would be a MEDIUM design or consistency item.
- `_lym/landing/summary.md` is stale against the fixes.
  It states "three seconds for an entry that is not settled yet", which the clamp makes unreachable.
  It states that "No log was added for a loaded script that misses the window", which `Flow.disarm` now contradicts.
  It says KWin is queried again only once the entry settles, but the give-up path now queries again too.
  Its Tests section leaves out the new runner rows and `TestFlow_PlaceLogsAnArmedScriptThatNeverSawItsWindow`.
  This would be a MEDIUM change-description item for whoever updates the summary before landing.
