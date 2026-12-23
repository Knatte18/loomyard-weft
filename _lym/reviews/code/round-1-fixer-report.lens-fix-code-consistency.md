```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 and F2 fixes agree with their surroundings and cover their whole sets.

Findings whose set I left unchecked: none. For F1, the parent's repo-wide search for `set pull_request` found no other text that tells how to change a new beam's start value. F2 is a single docstring, and it matches the code shown.

1. **LOW**: `contracts/orchrole/role-beams.md`, "For a task already running, run the same command in that task's worktree."
   - **Summary:** the line does not say that the value set in the task travels back to the beam when the task lands.
   - **Evidence:** `lym config --set` commits the file to the task's records branch. The records side is merged at landing (`internal/fabricengine/merge.go:364`, `f.records.ConflictedFiles()`), and my search of `merge*.go` found no exclusion for config files. The merge base holds the forked `off`. So if the beam is later set back to `off`, landing that task silently puts the task's value into the beam's `beam.yaml`. If the beam is set to a third value, the records merge conflicts.
   - **Limit:** this comes from reading the code. I did not drive a merge.

2. **LOW**: the same line.
   - **Summary:** the command has no effect in a running task whose `run_settings` or run profile already set `beam.pull_request`, and the line does not say so.
   - **Evidence:** Seed-Child writes those values to the task's local file (`internal/battenshed/seamchild.go:237-239`). That file is read before the worktree file the command writes (`internal/configengine/layers.go:721-728`).

Outside this change set: `internal/landingshed/finalize_pr.go:56` still speaks of "every task that inherits the prime's value". The fix neither touched nor reached it.

Tool calls (no throwaway repositories created):
- grep for config exclusion in the records merge: my context did not cover merge handling.
- grep for the records-side merge functions in `fabricengine` and `landingshed`: same gap.
- grep of `merge*.go` for config handling and a listing of the merge files: same gap.
- read of `mergepaths.go` and grep for notes that records are not merged: to rule out a documented exclusion.
