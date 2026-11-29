```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F6 fixes.

Findings left unchecked: none. I searched for F1, F2 and F5 and checked F3, F4 and F6 from context.

**MEDIUM: `start` still does not wait for a held run lock when a parked driver is live (F2, and so F6)**

- **Changed text:** the new `else if runLockHeld` branch in `internal/loomcli/start.go#runDriverSpawnAndWait`, and the statements added with it.
- **What is wrong:** the F2 set is "a run lock held over a non-running run", and one member is missed. With the run halted, a live driver strand, the park marker present and the run lock held, `mustSpawn` is false and `parkedLive` is true. `start` takes the `driverStrandLive || driverLockHeld` branch and calls `resumeParkedDriver` at once, without looking at `runLockHeld`.
- **Contrast with `resume`:** its `else if runLockHeld` comes before the marker check, so it waits. `TestResumeVerb_WaitsForThePark` has the row "a run lock released during the wait lets the parked driver be woken" (`marker: true, runLock: true`). `TestSpawnOrAwaitPark` has no counterpart.
- **Statements the code does not hold:**
  - `internal/loomcli/doc.go:104`: "A halted run whose run lock or Go driver lock is still held is waited for the same way, until the lock is released."
  - `docs/overview.md` (around 1175–1178): "`start` and `resume` wait for the park or the lock's release".
  - `_lym/landing/summary.md`: both verbs wait "for a run lock held over a non-running run to be released".
- **Sources of the claim:** the decision record says "Both verbs wait for the park, or for a run lock on a non-running run to be released". Commit f5802f6's message says the same, which F6 relies on.
- **Origin:** the review's proposed condition excluded `driverStrandLive`, and the fix followed that exclusion.

No other member of the F1 or F5 sets was missed:

- **F1:** all three gates now run through `refuseRestart` before each further attempt in both verbs.
- **F5:** the remaining "nothing was changed" statements are about `resume`, where they hold.

Tool calls:
1. Searched for "nothing changed" wording (F5). My context did not hold the repository-wide set.
2. Searched for park-wait and run-lock statements (F2). My context held only parts of the docs.
3. Searched for gate call sites and "refuses before" claims (F1). My context did not hold the post-edit set across the package and docs.
