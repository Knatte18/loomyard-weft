```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the fix's code changes (fix-code-correctness lens). I found no wrong result, no broken caller and no test that passes with its defect in place; there are two LOW wording gaps left by the F6 change.

1. **LOW**, `internal/shuttleengine/runoutputs.go`, the `ReadRunOutputs` doc comment.
   - The last sentence still says "It returns no outputs and no error for an absent root, and when neither rule finds a run."
   - Take a named strand with no readable record of its own, one undecodable record and no tied running run. Neither rule finds a run, but the new `strandName != "" && unreadable != nil` branch returns an error.

2. **LOW**, `internal/loomcli/outputpaths.go`, the `Long` help of `output-paths`.
   - It still says "Run by anyone else, it prints every agent run of the row in progress" and "It refuses when the worktree has no such run".
   - A strand with no record of its own, such as an orch standing in the worktree, is now refused when any record there does not decode. `internal/loomcli/doc.go` was updated to say so, but the help text was not.

What I traced and found sound:
- **`prepareStart`:** a failed write returns an error, and `launch` removes `runDir`. Both engines write `spec.Prompt` unchanged, so `start-prompt.md` matches the first `prompt.md`.
- **`runOutputsOf`:** a record without the new file falls back to `rs.PromptPath`.
- **Unreadable-record error:** `cmp.Or` keeps the first error, and `ReadRunOutputs` has only the one caller.
- **Tests:** each of the three new or changed assertions failed in the red check.

One limit that is not a finding, since the code does what F6 asked: if the caller's newest record is unreadable and an older record with the same strand name still exists, the older run's files are returned with success.

I made no tool calls beyond the inherited context and created no throwaway repository.
