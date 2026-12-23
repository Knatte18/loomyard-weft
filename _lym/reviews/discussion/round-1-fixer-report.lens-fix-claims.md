```yaml
lens: fix-claims
outcome: reported
```

Task: check, through the fix-claims lens, that the claims the fix added hold in the code at HEAD.

**LOW: D5, "On Windows that call ends nothing, and nothing is left to end: the runner's named job closed with it."**
- Summary: the second half is stated without a condition, but it holds only when the runner did get its named job, and only for processes that did not break away.
- Evidence:
  - `holdNamedJobPlatform` in `internal/proc/namedjob_windows.go` can fail at the create or the assign.
  - The model D4 names, `internal/shedverbs/loop.go:296-299`, then only logs a warning and goes on without a job.
  - `tieToParent` in `internal/verifyrun/tie_other.go` does nothing, so the script would then outlive the runner on Windows.
  - `proc.TerminateNamedJob` would report false, so D10's stop would end nothing either.
  - The record does not say what the runner does when the job is refused. D10's new text also concedes that a process started with the breakaway flag stays.

The other added claims hold:
- the `--set`/`--unset`-only call of the config guard
- the scope fallback
- `proc.KillTree` over a recorded group
- `runproc` signalling nothing on Windows
- `proc.Detach` setting no breakaway flag
- the 4-minute hold and the idle wait after it
- the field-by-field replay merge
- an empty strand name counting as the operator
- the single attempt at the parent lock
- `dirtyError` reading untracked files

Further calls:
- Grep of the `entrymerge` importers, `isOperatorOrOrchSession` and the scope errors: my context did not show that the board's replay uses `internal/entrymerge`, that an empty strand name passes as the operator, or which hosts refuse a scope.
- Read of `internal/runpusher/parent.go:478-560` and the `Paused` handling in `internal/parentlock/acquire.go`: my context showed neither the caller of `payOwedSteps` nor that a pause ends the lock wait before the first sleep.

No throwaway repository was created.
