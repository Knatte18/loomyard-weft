```yaml
lens: code-correctness
outcome: reported
```

Task: run each changed branch and error path of the diff through concrete inputs (lens: code-correctness).

**Cases run, by function and branch**
- `fixerRun.run`, remote unmoved (`remoteAfter == remoteBefore`): `TaskHead` is never read and the end stays as the session decided. Correct.
- `fixerRun.run`, fixed end, remote moved to the fixer's commit `f1`, head after the session is `f1`: `IsAncestor(f1, f1)` uses `fab.IsAncestor`, which is merge-base semantics and answers true for equal SHAs. Held, end fixed. Correct.
- `fixerRun.run`, remote moved to the start head `head-1` below the fixer's commit `f1`: `IsAncestor(head-1, f1)` is true, end fixed. Correct.
- `fixerRun.run`, remote moved to a foreign `remote-2` that the head lacks: not held, end pushed, `taskHead=f1` recorded. The halt names `f1..remote-2`, which is the range the worktree lacks. Correct.
- `fixerRun.run`, the fixer amends or rewrites a commit after the pusher sent it: the remote tip is no longer an ancestor of the head, so the run ends pushed. That matches "keep the stop for a remote tip that holds commits the task worktree does not have". Correct.
- `fixerRun.run`, `TaskHead` reads `refs/heads/<task branch>` and not HEAD (`internal/loomcli/landingdeps.go:215-218`): a fixer that switches branches or detaches HEAD still has the task branch tip read. Correct.
- `fixerRun.run` on the spent, dirty, no-report, timeout, escalate and unjudged ends with the move held: the run keeps its own halting end instead of ending pushed. On a spent end, `parentalign.go` now records `fixerHaltSpent`, where before it took the pushed halt. That is the intended change. Correct.
- `fixerRun.run` on a session error, a start failure or a `runErr`: each returns before any remote or head read, as before. Unchanged and correct.
- `fixerRun.run`, `TaskHead` fails after a moved ref: it returns a wrapped error with `session.rec`. The record on disk already holds the charged turns, and the caller sets `m.attempts = updated` and calls `fail` (`internal/landingshed/parentalign.go:394-397`). The record stays consistent, just as it does after a `remoteAfter` read failure. Correct.
- `fixerRun.run`, ref deleted (`remoteAfter == ""`): `TaskHead` is still read before the `remoteAfter != ""` guard, and its value goes into `outcome.taskHead`, which the deleted-ref halt never uses. A `TaskHead` failure here replaces the deleted-ref pushed halt with an error. Defect, low weight (finding 1).
- `fixerRun.run`, `IsAncestor` fails: the error wraps the cause and reads "test whether the task head holds …". Correct.
- `fixerOutcome.haltReason`, pushed end with a tip: cause and way forward name `taskHead`. Pushed end with a deleted ref: the branch is unchanged and never touches `taskHead`. Correct.

**Findings**

1. NIT, design, `internal/landingshed/fixerrun.go:189-192`. The task head is read before the deleted-ref check. Its value is unused for a deleted ref, and a failure of that read turns the deleted-ref pushed halt into a row error. That halt names the operator's way forward ("check why the task branch is gone from origin"); the error loses it. Fix: read `TaskHead` inside `if remoteAfter != ""`, or after it. Evidence: `fixerrun.go:187-205`, and `haltReason` at `fixerrun.go:418-421`, which ignores `taskHead` for a deleted ref.

Tool calls:
- Read the `TaskHead`, `TaskRemoteTip` and `IsAncestor` wiring in `internal/loomcli/landingdeps.go`, `internal/shedworktree/shedworktree.go` and `internal/landingshed/parentalign.go:380-420`. My context had only the fake seams, not the production implementations or the Parent-Align caller's error handling.
- Read the production `TaskHead`, `TaskRemoteTip` and `IsAncestor` bodies in `landingdeps.go`, to confirm `TaskHead` reads the task branch ref rather than HEAD, and how ancestry treats equal SHAs.
