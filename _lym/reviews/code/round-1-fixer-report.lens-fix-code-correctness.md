```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (lens fix-code-correctness).

**LOW**: `internal/gatecli/green.go`, the `greenEntry.CarriedFrom` comment ("is empty for a pass run on this tree") and the `covered` skip.
- **Summary:** an inert-carried entry written before this change has no `carried_from`, so a `--gate finalize` call on that same tree still reuses it.
- **Evidence:** `tierFingerprint` is unchanged, so such entries still match. `covered` skips only entries with `held.CarriedFrom != ""`, and the old `recordInertCarried` wrote `Whole: true` with no mark.
- **Reach:** only a worktree whose `green.json` already holds a carried entry for the tree being finalized. It ends at the next tree change. I did not run this case; it follows from reading the code.

No other findings. I traced these:
- **`covered`:** its callers (`subtract` and the one in `green_test.go`) pass the new argument correctly.
- **`with`:** a carried entry followed by packages keeps both, later packages merge, and a real whole pass replaces both.
- **`recordInertCarried`:** it runs only when `covered` found neither a whole entry nor packages, so it does not drop real passes, barring a concurrent write that would only cost a rerun.
- **`diffBaseGroups`:** `nil` `green` is still guarded, and a repeated Finalize gate of scope `diff` still reuses same-tree passes through `subtract`.
- **Added tests:** by tracing the code, each would fail with its defect in place:
  - The finalize row would be carried from the `parent-align` entry.
  - The scope-`diff` row would run only the guard step.
  - The `green_test.go` case would find no `./b` part.

Further tool calls: none.
