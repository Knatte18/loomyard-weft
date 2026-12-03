```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the diff's changes force outside the lines they touch.

**Per change: the set found, covered or not**

1. Lookup rule: a board entry's own files never decide `beam.window_placement` (`readsOwnFiles` in `dobbyengine/tasksetting.go`).
   - Package docs and comments: `dobbyengine/doc.go:344`, the `tasksetting.go` file header, the `TaskSettingPlace.Entry` comment, the `LookupWindowPlacement` and `LookupWithSource` comments and the `template.yaml` comment. **Covered.**
   - Rule document `pattern/PATTERN-config-layers.md`, section "Per-task beam settings", line 135, which reads: "A task with a worktree on this machine reads that worktree's own files first, for every key but the two account keys". **Not covered.** Its bullet at line 153 lists the keys a plain project's `run_settings` may hold and is still accurate.
   - `hubgeom/tasksetting.go:39` says a task, note or plain project is a place "of its worktree's own files on this machine". This describes the chain's geometry, and the lookup decides which keys use those files. **Acceptable**, no finding.
   - `hubgeom` `BeamModes` and `readBeamSetting` read the root and beams only, never entry heads. **Unaffected.**
   - `docs/research/bolt-readme-settings-study.md:57` records the forked-copy behaviour as an observation. It is a dated study, and this change does not act on it (its preamble has status `acted-on` for another change). **No finding.**
   - Help texts: the `boardcli` upsert help at `cli.go:737` lists `window_placement` as a per-task `run_settings` key, which is still true. The `desktophook` `template.yaml` line 3 ("beam.window_placement overrides it per task") is still true. **Covered.**
   - `configcli`: `doc.go:26` and `refuseDefaultDeniedSet` deal only with the default layer. Nothing in `configcli` tells a user who sets the key in a task worktree that the value no longer counts. The scope lens owns this, so it is only noted here.
   - Tests: `tasksetting_test.go:65` (`lookupAsText`) and line 217 call `LookupWindowPlacement`. Neither asserts that an entry's own file wins for this key, and the verify gate reports any that break. The reedcli integration tests were moved to `run_settings`. **Covered.**

2. `windowPlacementMode` signature now returns `(mode, modeFrom, err)` and has a new way-forward text.
   - Callers: `placementRequest` in `placewindowchild.go:171` and `retileWindowMode` in `retile.go:34`. The arm path reaches it through `placementRequest` (`armwindowchild.go`). **Covered.**
   - Tests or docs asserting the old way-forward text ("run `lym config beam --set ...` in that worktree, or set it in the task's run_settings"): grep found none. **Covered.**

3. `kwinplace.Request.ModeFrom` and the new log lines in `arm.go` and `flow.go`.
   - The only producer is `placementRequest`. `RetileRequest` does not use `Request`, so it is unaffected. `kwinplace/doc.go` was updated for the log lines. No test asserts the log fields. **Covered.**

4. Test helpers `upsertBoardEntry` and `upsertTaskWithWindowPlacement` replace the inline board upsert and the `configengine.Set` on the task's file. These are test-only and confined to `placewindowchild_integration_test.go`. **Covered.**

5. Commit messages and departures. No `Pattern-Departure:` trailer appears in the range, yet the code now departs from the documented rule at `PATTERN-config-layers.md:135` (finding 1). A `Root-Cause:` trailer is present on `a8ce3c091`, and its defect is the one the diff changes. No declared PATTERN changes are rendered in the directive, so there is nothing to check under that bullet.

**Findings**

1. **BLOCKING, consistency.** Location: `pattern/PATTERN-config-layers.md:135`.
   - Summary: the constraint background still says a task's worktree files are read first "for every key but the two account keys". The diff now skips them for `beam.window_placement` too, does not update the background, and carries no `Pattern-Departure:` trailer.
   - Fix: add `beam.window_placement` to that exception in the bullet, with its reason (the forked `beam.yaml` holds the parent's value as it stood at the fork). Line 138 ("A task then reads its entry's values") is consistent once 135 is updated.
   - Evidence: `pattern/PATTERN-config-layers.md:135` against `internal/dobbyengine/tasksetting.go:312` and `:339-341`.

No throwaway repositories were created.

Tool calls:
1. Grep for callers and tests of `windowPlacementMode`, `LookupWindowPlacement` and the old way-forward text, plus stencils and markdown naming `window_placement`. The manifest had no search for tests asserting the old message or for stencils.
2. Read `dobbyengine/doc.go:325-350` and the study's preamble and index entry. The manifest had only the doc.go hunk and the study's lines 50-62.
3. Grep of `configcli` and `dobbyengine/doc.go` for per-task and `run_settings` wording in help and docs. The manifest had not covered the `configcli` docs.
