```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed, which is `describeSession` in `show.go`, the new `TestArea` link step and the `TestRuleset/ContractOf` subtest.

**Findings**

1. **LOW** — the `RequireWarpWorktree` error text in `describeSession` (`internal/areacli/show.go`).
   - **Summary:** The message gives two "way forward" instructions that contradict each other, and the first one is wrong for `show`.
   - **Evidence:** For `--task foo-weft` the wrapped error reads `area: --task "foo-weft" names no task worktree: fabricengine: not a warp worktree: <path> is the records sibling of a pair, not a warp worktree; run lym from the paired warp worktree instead; way forward: name a task worktree by its directory name, such as the task's slug`. The wrapped text tells the user to run lym from the paired worktree, but `show` runs from the host and takes `--task`. The result is correct, since the verb refuses. Only the wording misleads.

No other findings. Each step I ran by hand:

- **Empty task:** It becomes `<task>`. The anchor reader returns `fs.ErrNotExist`, so `anchorRelOrRoot` gives `"."`. The worktree path is `<hub>/<task>`. It has no `-weft` suffix and is not `_bolt`, so `RequireWarpWorktree` returns nil.
- **`--task linked` with a planted link:** The reader never touches the disk, so no read happens under the hub, and the contract prints.
- **`--task foo-weft`:** The error above is returned. `describeArea` passes it to `output.Err` and show exits 1.
- **Caller check:** `describeSession` has one caller, `describeArea`. Its signature is unchanged, and the tier0 run of both packages passed.
- **New `TestArea` step:** The fixer's red-check broke the fix and the step failed with exit 1 and a leaked-anchor error naming `/distinctive-leak-marker`. With the fix in place it passed. The planted `linked-weft` directory is removed in `t.Cleanup`, so later subtests don't see it.
- **`ContractOf` subtest:** `got` is built before the subtest and never mutated, and `ContractOf` is pure. The parallel subtest therefore reads it safely. The fixer's red-check broke the execute branch of `ContractOf`, and the subtest failed on the `Execute` list.

Tool calls: none. My context already held every file and the red-check output, so I made no further calls.

Throwaway repositories created: none.
