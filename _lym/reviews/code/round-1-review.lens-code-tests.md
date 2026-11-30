```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if that behaviour broke.

**Behaviours and the tests that pin them**

1. `AheadCreates` reads Create targets, strips a `plan:` handle, reads a Rename New side, adds the unit of a created member and adds created files, and leaves Edit refs and a Rename Old side out. Pinned by `TestAheadCreates` (`internal/planparser/ahead_test.go:106-147`).
2. `AheadScope.Creates` matches through Refs and through a self glyph of a path. `CreatesPath` and `Creates` on a nil scope return false. Pinned by `TestAheadCreates` (the `docs/new.md#`, `none` and `CreatesPath` rows).
3. `checkPathMissing` reads a path the ahead scope creates as present. Pinned by `TestValidate_AheadScope`, first subtest.
4. `Plan.Reparse` keeps `Ahead`. Pinned by `TestValidate_AheadScope`, the "reparsed plan keeps the scope" subtest.
5. `resolvePass` keeps a ref the ahead scope creates out of the status check. Pinned by `TestValidateFormat_AheadScope` (`internal/planglyph/planglyph_test.go`, new rows), on a member glyph and a file self glyph in Uses.
6. `ValidatePlan` sets the scope while the record is unmerged, drops it once the record is merged, and checks the tree alone with no record or with `SkipAheadSnapshots` set. Pinned by `TestValidatePlan_AheadSnapshots`, but only for a file path in a `language: none` plan (see F1).
7. `AheadSnapshotDirs` returns the snapshot directory for an unmerged record and nothing for a merged record or no record. Pinned by `TestValidatePlan_AheadSnapshots` (the `wantDirs` column).
8. `aheadScope` skips a snapshot whose plan directory exists but is empty. Pinned by `TestValidatePlan_AheadSnapshotRead`, first subtest.
9. `aheadScope` skips a snapshot with no plan directory at all (the `fs.ErrNotExist` branch). None (see F4).
10. A snapshot plan that does not parse fails with the goto to Ahead-Check as its way forward. Pinned by `TestValidatePlan_AheadSnapshotRead`, second subtest.
11. `ValidatePlan` with `SkipAheadSnapshots` on a plan whose `Ahead` field is already set. None. The field is left as it was; whether that is a defect belongs to the correctness lens.
12. `PlanTable` / `aheadSnapshotsBlock` renders the snapshot bullets into the lead prompt and leaves no stray marker. Pinned by `TestPlanTable`'s "snapshot directories reach the lead prompt" subtest.
13. With no snapshots, the prompt keeps its earlier bytes, as the commit message and summary claim. None (see F3). The subtest only checks that the phrases are absent.
14. The loomcli wiring passes `AheadSnapshotDirs(location.AnchorPath())` into `PlanTable`, and an error from it stops the table build. None (see F2).
15. Stencil registry and marker placement (`loom-fragment-plan-ahead` with `snapshot_dirs`, and `ahead_snapshots` in Step 1). Pinned by `TestStencils_TopLevelMarkers` and `TestStencils_MarkerPositions` (`contracts/stencils/markers_test.go`).
16. The anchor-path helpers `PlanAheadRecordAt`, `PlanAheadRecordLockAt` and `AheadSnapshotsAt`. Covered indirectly by `TestValidatePlan_AheadSnapshots`, which uses them for both the fixture and the code under test.
17. The new `PlanTable` argument at its other call sites (`discussion_test.go`, `shuttleparity`). Covered by the existing tests, which pass nil.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/loomshed/aheadscope_test.go:147` (`TestValidatePlan_AheadSnapshots`).
  The D4 acceptance criterion asks that the plan gate pass "a card that edits a glyph a snapshot plan creates" while the record is unmerged, and report it once the record is merged and the tree lacks the symbol. No test covers this through the gate.
  The gate-level test uses only a file path (`internal/dep/new.go`) in a `language: none` plan, built by `oneGroupPlan` at `aheadscope_test.go:103`. Under `none`, `resolvePass` returns at once, so a member glyph never reaches the gate's resolve pass in any row before or after the merged mark.
  The glyph exemption is tested only at the planglyph level, by `TestValidateFormat_AheadScope`, which sets `plan.Ahead` by hand. Nothing checks that `ValidatePlan` builds a scope from a Go snapshot plan's `plan:&lt;unit&gt;#&lt;Member&gt;` Create that matches the current card's `&lt;unit&gt;#&lt;Member&gt;` Edit target.
- **F2 — LOW, design.** Location: `internal/loomcli/wiring.go:1157`.
  The Plan-Write table builder now reads `loomshed.AheadSnapshotDirs` and passes the result to `PlanTable`. No test reaches this: `internal/loomcli/wiring_test.go` calls `c.env.PlanTable()` at lines 490 and 1425 without seeding a plan-ahead record.
  If the wiring passed nil, or a wrong anchor, no test would fail. This is the delivered behaviour "Plan-Write's table … gaining the snapshot directories as inputs while the record exists and is not marked merged".
- **F3 — LOW, design.** Location: `internal/loomengine/plan_test.go`, the subtest "the snapshot directories reach the lead prompt as design context, and none render nothing".
  The commit message (870636458) and `summary.md` claim that with no snapshots, or a merged record, the prompt keeps its earlier bytes. The test checks only that three phrases are absent and that no `{{` remains.
  The template edit turned a blank line into the marker line (`loom-template-plan.md`, diff line 57). A rendering that dropped or doubled that blank line would pass the test.
- **F4 — LOW, design.** Location: `internal/loomshed/aheadscope.go:59`.
  The `fs.ErrNotExist` branch, a snapshot directory with no `plan/` subdirectory, has no test row. `seedAheadRun` always runs `MkdirAll` on the plan directory (`aheadscope_test.go:118`), so "a snapshot with no plan file" exercises only the empty-directory half of the condition.
- **F5 — LOW, design (test economy: assertion on static stencil prose).** Location: `internal/loomengine/plan_test.go`, same subtest, phrase list (diff line 184).
  It asserts two static sentences of `loom-fragment-plan-ahead.md`: `"design context your plan builds on, never as scope"` and `"never by the dependency's `plan:` handle"`. That is prose the wording-criteria review owns.
  The snapshot-directory bullet (`"- `" + snapshotDir + "`"`) alone pins that the fragment rendered.
- **F6 — NIT, consistency.** Location: `internal/planglyph/planglyph_test.go` (`TestValidateFormat_AheadScope`) and `internal/planparser/ahead_test.go:158-174`.
  Both table loops run their rows inline, without `t.Run` subtests, unlike the repository's table-driven convention (golang-testing skill, "Table-driven tests"). A failing row reports only through its message prefix.

Tool calls:
1. Grepped for tests referencing `AheadSnapshotDirs`, `ahead_snapshots` or `PlanTable`, plus `setOffParagraph` and any byte-identity assertion. My context did not show which tests cover the wiring or what an empty block renders.
2. Grepped `internal/loomcli/wiring_test.go` for `PlanTable` and plan-ahead use, and ran `git diff --stat` over the test files. My context lacked whether the loomcli wiring tests seed a plan-ahead record.
