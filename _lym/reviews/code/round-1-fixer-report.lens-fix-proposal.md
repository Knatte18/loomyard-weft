```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer applied as proposed (F1 to F7) through the fix-proposal lens.

**LOW: F5, the `RequireWarpWorktree` refusal in `describeSession` (`internal/areacli/show.go`)**
- **Summary:** The refusal carries two conflicting ways forward.
- **Evidence:** `fabricengine.RequireWarpWorktree` already words its error as "...run lym from the paired warp worktree instead" (`fabric.go:119-124`). The proposal wraps it with `%w; way forward: name a task worktree by its directory name, such as the task's slug`. An operator who passes `--task foo-weft` gets "run lym from the paired warp worktree" and then "name a task worktree by its directory name". The first tells them to change their working directory, which does nothing for `area show`.
- **Case:** `lym area show --task foo-weft`.
- **Effect:** The message is confusing but not wrong, and the refusal itself works.

No other proposal breaks anything:
- **F1:** the always-absent reader gives `AnchorRel` "." through `anchorRelOrRoot`, which feeds neither `WorktreePath` nor `RecordsWorktree`, so the printed paths stay the same. The `doc.go` line "show reads nothing in the hub for it" is now true.
- **F5, stand-in:** `<task>` has no `-weft` suffix and is not the Bolt directory name, so the new check passes it and needs no skip.
- **F2:** the planted content `/distinctive-leak-marker` is an absolute anchor. `ValidateAnchorRel` rejects it with an error that quotes the content, so the old `NamedWorktree` call would leak it. The fixer's red-check showed this.
- **F6:** the `ContractOf` subtest reads `got` after it is built, and both subtests run in parallel without sharing mutable state.
- **F3, F4, F7:** wording only. The F7 phrase "the home folder itself or a folder above it" matches the `WriteRowOnHome` and `WriteRowAboveHome` rows in `TestCheckWrites`.

Throwaway repositories created: none.

Further tool calls: none. My context already held every file and the review.
