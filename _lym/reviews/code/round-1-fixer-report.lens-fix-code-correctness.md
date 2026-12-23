```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

The only Go change is the docstring and one comment in `writeNewBeamSettings`, with no change in behaviour, signature, callers or tests. Both match the code. I have one finding, in the instruction text the fix added.

**LOW**: `contracts/orchrole/role-beams.md`, added line "For a task already running, run the same command in that task's worktree."
- **Summary:** the command changes nothing, and says nothing about it, for a running task whose local `beam.yaml` already holds `pull_request`.
- **Evidence:** the command writes the tracked worktree layer. Seed-Child writes the task's `run_settings`, and its run profile's block, into the local file (`internal/battenshed/seamchild.go:163-241`, `internal/battencli/runsettings.go:107-120`). `configengine.TopLevelValue` reads the highest layer first (`internal/configengine/layers.go:721`), so the local value wins.
- **Example:** a task seeded with `run_settings` `{"beam": {"pull_request": "trail"}}`. The operator asks for `review` and the orch runs the command as written. The set succeeds, and the task still lands as `trail` with no review.
- **Way to reach it:** the next added sentence tells the reader to set the key in a task's `run_settings`, which produces exactly this state. The `--layer local` form of the command would be needed for such a task.

Extra tool calls: none. I created no throwaway repositories.
