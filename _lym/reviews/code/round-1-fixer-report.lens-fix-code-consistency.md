```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the fix change set for agreement with its sibling callers, tests, docs and sets.

Findings whose set I left unchecked: none.

1. **MEDIUM**: `_lym/landing/summary.md`, "Telling old and new `@off` cells apart", left unchanged by the F1 fix.
   - It still says: "An `@off` cell typed by hand, or in the editor, into a file without the marker counts as an old one and is removed."
   - `editOne` and `copyStagedToHub` now refuse such an editor save through `refuseUncarriedOffCells`, so only a hand edit still behaves that way.
   - Editing the file requires `lym loom validate-description` afterwards.

2. **LOW**: `internal/hubreconcile/doc.go:30-32`, the twin of the F4 sentence added to `reconcileWorktree`'s docstring.
   - The package doc says a failed worktree step "restores only the files its own walk wrote. It restores a file only while no one has written it since."
   - The cell-name marker is now an exception: the walk wrote it and nobody rewrote it, yet it is kept when another process changed `beam.yaml`.

3. **LOW**: `internal/configcli/configcli.go`, the `--set` branch of `dispatch`, the twin of the F2 fix that only `--unset` got.
   - Take an uncarried file holding `queue-move@halts: operator`, then run `--set autonomy_cells.queue-move@halts=orch`.
   - `admitCellWrite` carries the entry to `queue-move@off`, and the set then adds `queue-move@halts: orch` beside it.
   - In the now-marked file, `currentCellName` reports the earlier name as gone, so the command reports success while the verdict stays `operator`.
   - `checkAutonomyCell`'s set way forward prints the name as the file writes it, so lym itself can suggest such a command.
   - The behaviour predates this fix, and I traced it from the code without running it.

Checked with no finding:
- **F1:** `menu` goes through `editOne`, and both editor write paths for the worktree and default layers have the check.
- **F3:** no other reader of the cells needs the per-file join.
- **F4:** the three `ownWrites` sites left unchanged run before the marker is written.
- **F5:** both callers of `admitCellWrite` are updated.
- **F6:** the other "board marker" comments refer to hub-wide markers and are correct.

Tool calls:
- Read `_lym/landing/summary.md`; my context had only the review's mention of it.
- Grepped non-test Go for `autonomy_cells` / `AutonomyCellsKey` to find other readers and writers; my context held only the files the fixer opened.
- Grepped docs, patterns and comments for "board marker" and carried-name wording; these sites were not in my context.
- Grepped `internal/hubreconcile/doc.go`, `internal/hubgeom/doc.go` and the autonomy docs for restore and cell text; none of these had been read.

I created no throwaway repositories.
