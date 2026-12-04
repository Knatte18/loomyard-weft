```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1, F2 and F4 (fixed as proposed) and F3 (fixed with an adapted change).

**Findings**

1. **MEDIUM**: `assertBoardTrackedCleanBut` in `internal/hubreconcile/ensure_integration_test.go`, called in `TestEnsure_StaleWalk` in place of `assertConfigDirClean`.
   - The new check is narrower than the one it replaces. `--untracked-files=no` stops it seeing untracked files anywhere on the board, including the config dir.
   - The old `assertConfigDirClean` ran `git status --porcelain` over the config dir, which does report untracked files there.
   - Concrete case: a walk that leaves a stray untracked file in the config dir, such as a temp or merge leftover, failed the old check and passes the new one.
   - The gate output showed the untracked files are the board's rendered files (`README.md`, `board.html` and others), which sit outside the config dir. So keeping `assertConfigDirClean(t, board)` beside the new helper would still pass.
   - The review's F3 asked to restore the old strength, and this change keeps it only for tracked paths. The fix commit also carries no `Loosened-Check` trailer for the untracked part.

2. **LOW**: `advanceTriage` in `internal/dobbyengine/triage.go`, the added `memory.Seen = nil` and `memory.DueListed = nil` under `if first`.
   - Case: an older record lists note N in `seen`, and at the first tick N's chain is unread (`ChainUnread`).
   - N is not `covered()`, so it is not held, and the cleared `Seen` no longer holds it either.
   - When N's chain later reads, N counts as fresh and is listed as new a second time. Before the change it stayed in `Seen`.
   - The proposal clears the sets wholesale, where D8, which the review's rejected code-correctness F2 relies on, says an unread note "gains no set". Clearing only slugs that are covered at the first tick, or only slugs whose chain read, would avoid this.
   - The new test row seeds only a covered, readable note, so it does not catch this.

**No findings** for F1 and F4:
- F1: `Actions()` moves to `export_test.go`, which already imports `slices`. Its only caller, `stopclass_test.go`, is in `package stopclass_test`, so it reaches the function through the export.
- F4: the rename covers the declaration, all three uses and the comment. The format strings it builds are unchanged.

**Tool calls:** none made; the context already held every file read.
