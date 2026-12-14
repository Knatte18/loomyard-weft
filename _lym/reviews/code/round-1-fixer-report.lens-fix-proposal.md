```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out.

1. **MEDIUM**: `internal/hubview/runhalts.go`, `runHalts`: `runningAgain := run.State == runfsm.Running || run.State == runfsm.Landing`, carrying F3's "no later entry means resumed" proposal. A halt of the batten run itself can read as "resumed" while the run is still blocked.
   - **Case:** batten blocks at `Run-Shed` or later before a child status exists.
   - **History:** `readRuns` then uses batten's history, and `internal/battencli/drive.go:391` stamps halt facts on it.
   - **State:** `Halted` requires `ChildFound` (`internal/runfsm/state.go`, the `Halted` entry), so `BattenStarted` derives `Running`.
   - **Result:** the last halt shows `resumed`. Before the fix it showed `open`, which was right.
   - **Scope:** the path is narrow. I did not reproduce it in a test.
   - **Possible fix:** judge "running again" from the shed state of the status whose history is shown (`running`), not from the derived run state.

2. **LOW**: `internal/hubview/runs.go`, the comment "WorktreeHere reports that the run's task worktree stands on this machine" (F6's proposed field). `readRuns` `continue`s for an `OwnedElsewhere` run before it sets the field. The field is therefore false for such a run even when its worktree stands here, which `docs/hub-view.md` treats as a possible case ("whether or not its task worktree stands here"). The buttons behave as before, so only the comment overstates.

I found no breakage in F1, F4, F5, F7, F8 or F10. For F7, a folded entry keeps its first `StartedAt`, so the time shown stays right.

I created no throwaway repositories.

Tool calls:
- Grep for `StartedAt` in `internal/shedengine`, to find where a call's start is stamped, which my context did not show.
- Read `run.go` around the start stamp and `appendOrFold`, to check the fold rule behind F7, not in my context.
- Grep for halt-facts writers in `shedengine` and `battencli`, to learn whether batten halts carry them, not in my context.
- Read `haltfacts.go` and grep for `RecordHaltFacts` callers, to confirm batten stamps its own history, not in my context.
