---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/configreg/runsettings.go#refuseMovedAcross
    summary: "A settings block holding an empty old area (`loom: {discussion: {}}`) or an empty retired object (`tapestry: {}`) is refused on the read paths, though D4 and D5 say a read never refuses an old name."
    fix: "In `refuseMovedAcross` (internal/configreg/runsettings.go, package configreg), skip a key whose value is an empty `map[string]any` instead of passing its path to `movedAcrossName`. In the unregistered-module branch of `PrepareRunSettings`, when the module is a key of `RetiredModules()` and its settings object is empty, drop it with `continue` as the registered `tapestry` module's empty object was dropped before, instead of returning the module-not-registered refusal. Add one row to the `TestPrepareRunSettings` table in internal/configreg/runsettings_test.go with `tapestry: {}` and `loom: {discussion: {}}` that passes. Unverified: whether `MoveRunSettings` already drops an empty retired object on the read path; read it before choosing which of the two edits is needed."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/configreg/runsettings_test.go#TestProfilesCheckLoad
    summary: "Two rows of tests that exist at the review base are loosened with no `Loosened-Check:` trailer on any commit of the range: TestProfilesCheckLoad's `a moved key is refused naming the profile, the recipe and both full names` became `a moved key passes, moved in memory`, and battencli's TestPrepareRunSettings `a moved task key is Stuck naming both full names and no way forward` became `a moved task key seeds its new name`."
    fix: "Add a commit to the range whose message carries a `Loosened-Check:` trailer naming both rows (internal/configreg/runsettings_test.go TestProfilesCheckLoad, internal/battencli/runsettings_test.go TestPrepareRunSettings) and the cause: D4 moves old names in memory on every settings read, so a read no longer refuses `loom.code_max_bounces`. The refusal of a moved key on write stays pinned by TestDispatchSet's `set of a moved key is refused naming the set of its new path` row. The rubric asks for a measured cause; the cause here is the record's D4 text, so if the author wants the rows kept strict instead, restore the two refusal rows for an in-module old name on the write path (`checkProfilesWrite` and `validateRunSettings`) and keep the new rows beside them."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/yamlengine/move.go#MoveBetween
    summary: "A scalar old leaf whose new path is already an area in the target (`tapestry.plan: opus` against a `jacquard.yaml` holding `plan.max_bounces`) is dropped as new-set, and an old leaf under a path where the target holds a scalar returns an error that fails the whole reconcile."
    fix: "For the scalar-over-area case, keep the drop D2 words and make it visible: the Moved line already reports a `MoveDroppedNewSet` drop, so only confirm a row of `TestMoveBetween` pins that the scalar `tapestry.plan` is reported as dropped when `jacquard.plan` is an area. For the area-over-scalar case, make `MoveBetween` drop the old leaf with a `MoveDroppedNewSet` outcome when `parentMappingOf` meets a non-mapping on the new path, instead of returning its error, so one malformed target file does not fail the reconcile of every worktree; add the row to `TestMoveBetween` in place of its `a non-mapping on the new path is refused` row only if the author accepts that loosening, and otherwise leave the error and raise this as a decision. Unverified: whether a target file holding a scalar where the template has an area can pass the strict load that precedes any reconcile."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/preflightshed/doc.go:11
    summary: "Four places still say the loom or tapestry config, though the tapestry module no longer exists: internal/preflightshed/doc.go lines 11 and 17, internal/loomcli/cli.go line 286 and docs/shared-libs/configengine.md line 149."
    fix: "Replace `loom or tapestry config` with `loom or jacquard config` in internal/preflightshed/doc.go (lines 11 and 17), internal/loomcli/cli.go (line 286) and docs/shared-libs/configengine.md (line 149), as internal/configcli/configcli.go already reads."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/configreg/runsettings.go#movedAcrossName
    summary: "`movedAcrossName` calls `RetiredModules()`, which calls `Modules()` and each module's `Spec()`, once per leaf key of a settings block and once per `CheckSettingKey` call."
    fix: "Compute `RetiredModules()` once per `refuseMovedAcross` or `PrepareRunSettings` call and pass the map to `movedAcrossName`, or cache it where `Modules()` is built. Keep `RetiredModules` exported with its current result."
---

### [MEDIUM] Empty old areas in a settings block are refused on a read

**Location:** internal/configreg/runsettings.go#refuseMovedAcross

**Issue:** `refuseMovedAcross` recurses only into non-empty maps, so `discussion: {}` under `loom` reaches `movedAcrossName`, which `loomMovedAway` answers, and the block is refused.
`MoveRunSettings` expands leaves, so an empty area has none to move and stays.
`checkProfiles` and the run seed then refuse the block, which halts a run that D4 and D5 say never halts on an old name.
`tapestry: {}` falls to the module-not-registered refusal where the registered module's empty object was dropped before.

### [MEDIUM] Loosened rows without a `Loosened-Check:` trailer

**Location:** internal/configreg/runsettings_test.go#TestProfilesCheckLoad

**Issue:** The two refusal rows became pass rows in tests that exist at the review base, and no commit of the range carries the trailer the rubric asks for.
The change follows D4, but the trailer is the rubric's way to record it.

### [LOW] `MoveBetween` drops a scalar over an area and errors on an area over a scalar

**Location:** internal/yamlengine/move.go#MoveBetween

**Issue:** The new-set branch treats any existing node at the new path as set, so an old scalar loses to a target area.
`parentMappingOf` returns an error when the target holds a scalar on the way, and `moveAcrossModules` returns it as a `FileError`, which fails the walk for that worktree.

### [LOW] Prose still names the retired tapestry config

**Location:** internal/preflightshed/doc.go:11

**Issue:** Four sentences name the loom or tapestry config; D6 renames every doc and comment that names the module.

### [NIT] Module specs rebuilt per key

**Location:** internal/configreg/runsettings.go#movedAcrossName

**Issue:** `RetiredModules` rebuilds every module spec on each call, and the callers call it per key.
The output is correct.

## Rejected

- code-tests: the `--layer default --apply` integration subtest does not assert the board commits the stub's removal. A single case; `ChangedFilesRel` puts the file in `written`, and the broad walk test pins the commit.
- code-tests: `TestMoveSettings` rows duplicate the walk test. They are cheap tier0 corners of the table the walk reads, which the repository's test rules ask for.
- code-tests: the two `RemoveRetiredStubs` rows could merge. They pin two behaviours, the stub-only file and the file the move empties.
- code-scope: the help-text wording dropped by the Long-text trim commit. Forced by the cap the new wording hit, by the lens's own reading.
- The decision record's acceptance row for load-time warnings (`TestLoadConfig_Loads`, `TestLoadConfig_Refuses`) was not judged: the loomengine test diffs were not read in this round.
