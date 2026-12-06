---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/hubtemplates_integration_test.go#stampRunningBuild
    summary: stampRunningBuild hand-writes hubreconcile's build stamp record, a new package-wide stand-in that PATTERN-test-stand-ins forbids
    fix: "In internal/battencli/hubtemplates_integration_test.go delete stampRunningBuild and make copyHub and copyRegistered return hubforge.CopyHub(t, shape) and hubforge.CopyRegistered(t, registration) unchanged (or replace their call sites with the hubforge calls and delete both helpers), dropping the now-unused imports encoding/json, os, path/filepath, buildvcs, configreg and hubreconcile; update the file header and the summary's 'Stamped copies' bullet to match. The alternative of producing the stamp through the real module, hubreconcile.Ensure on each template at build time, is unverified: Registration.Build must push every board commit it makes and Ensure commits what it writes, and Ensure on each copy instead would run the walk the helper exists to skip. The pre-existing inline stamp in lifecycle_integration_test.go is base code this finding does not ask to change."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/dobbyruns_integration_test.go:148
    summary: The removed CoveredByAHold row was the only test that pinned DobbyRuns reading the pause record into a view's coverage fields; the goal asks every pinned behaviour to stay covered and the summary claims it does
    fix: "In TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold add a row field (for example livePause bool) and one row whose pause record holds a live entry for scope subject; before calling DobbyRuns, write it at pausePath with pauserecord.Update(pausePath, now, func(r *pauserecord.Record) error { r.Live = append(r.Live, pauserecord.Entry{Scope: \"subject\", PausedAt: <fixed time>, HoldReason: \"waits on review\"}); return nil }), and assert the view's Covered, PausedSince and PauseHold against the literal time and true. Restore the header phrase 'pause hold' at line 2. Unverified: that the row fails once dobbyreads.go:373 or :392 stops passing the read record's coverage."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/hubslots_test.go:72
    summary: Every tier0 leave-out row expects OtherRuns 0 and no row shows the temp-dir rig counting a run, so a rig that never lists the run passes every row
    fix: "In TestHubSlots_LeavesOutARunThatHoldsNoSlot add a want field (dobbyengine.HubSlots) to the table, set MaxRuns 8 on the seven existing rows, and add a row ARunThatHoldsASlotCounts with dobby a-beam, entries draft and status running wanting {MaxRuns: 8, OtherRuns: 1}; assert got == tt.want. Rename the test if it no longer only covers leave-outs. Unverified: that pairteardown's RunListing.Read over the temp-dir prime returns either an error (counted after a warning) or records runfsm.Judge does not read as parked, so the new row reads 1; run it to confirm."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/battencli/dobbyreads.go#HubSlots
    summary: The diff does not make the speed change the goal asks for; tier1 shows no speed-up against the 10 s target and only statusRunView moves into code that does no I/O
    fix: "Defer to the run's parent, who chooses one of two: accept the work as it stands, with the measured tier1 figures and the unmet 10 s target as the summary states them, and file the remaining rewrite as a board note; or keep the goal and send the task on, splitting the package's I/O-free decisions (for example HubSlots' leave-out rules at dobbyreads.go:170-203) into pure functions tested as tier0 rows and cutting the tier1 fixtures further, then measuring again under the granted calls."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/hubtemplates_integration_test.go:58
    summary: Comments and the summary say the serial tests copy one template, but serial tests also copy the Shape{Anchor:"."} template, so the serial phase builds two
    fix: "Rewrite hubtemplates_integration_test.go:58 to say the serial catch-up and pusher tests copy this template so they add none beyond the closed '.' shape the other serial tests copy; make the same correction to the comment at teardownpush_integration_test.go:192 and to the summary's line 26 ('The serial tests now copy one template'). The serial copies of the '.' shape are TestHubCatchUp's no-worktree-registration subtest, TestBattenIntegration_CommandRowsIgnoreACommandSetInTheTasksTrackedLayer, TestBattenIntegration_RunReconcilesTheHubBeforeAndThePairAfterCreating and the two Setenv tests in accountpick_integration_test.go."
---

### [BLOCKING] The build stamp is a hand-written stand-in for hubreconcile's record

**Location:** `internal/battencli/hubtemplates_integration_test.go#stampRunningBuild`

**Issue:** `stampRunningBuild` marshals `{"build_key": BuildKey(...)}` and writes it at `hubreconcile.Geometry.StampPath()`.
That file is hubreconcile's record: its type `stamp` and its writer `writeStamp` are unexported (`internal/hubreconcile/stamp.go:21,59`), and its only exported producer is `Ensure`.
PATTERN-test-stand-ins says a test never hand-writes another module's records, and no change adds a stand-in the rule forbids.
Every `copyHub` and `copyRegistered` call in the package now goes through it.
If hubreconcile's stamp format or currency check changes, these copies keep passing against a format that no longer exists.
The summary offers no measured gain for the skipped walk that would weigh against dropping it.

### [MEDIUM] DobbyRuns' read of the pause record is no longer pinned

**Location:** `internal/battencli/dobbyruns_integration_test.go:148`

**Issue:** `DobbyRunsOf` reads the pause record (`dobbyreads.go:373`) and hands each view `record.CoverageOf(slug, now)` (`dobbyreads.go:392`).
The removed row `CoveredByAHoldReadsThePauseTimeTheHoldTheLastLiftAndTheNewestFoldedCall` was the only test that wrote a pause record and read it back through `DobbyRuns`.
Every remaining `DobbyRuns` test passes a pause path that holds no file.
`TestStatusRunView` is handed a coverage value directly and never reaches the read.
The goal asks that every behaviour the old tests pinned stays covered.
The summary's line 37 claims this, and the claim does not hold for this read.
No `Loosened-Check:` trailer names the removed assertions.

### [MEDIUM] The tier0 HubSlots rows have no counting row

**Location:** `internal/battencli/hubslots_test.go:72`

**Issue:** Each of the seven rows expects `{MaxRuns: 8}`.
Under the old tier1 table, the same rig also had rows that counted a run, so a rig that dropped the run before any leave-out rule failed those rows.
The new table has no such row.
If `shedrun.List`, `ReadSeed` or the stubbed parent lookup stopped finding `subject`, every row would still pass.
The moved assertions are therefore looser than the ones they replace.

### [MEDIUM] The speed goal is not met

**Location:** `internal/battencli/dobbyreads.go#HubSlots`

**Issue:** The goal asks for a rewrite in the style of fabricengine, from 29–39 s toward 10 s at tier1, with the package's decisions moved into code that does no I/O.
The summary's own table shows tier1 at 16.13 s and 30.77 s after, against 14.93 s and 25.20 s before, and it states there is no speed-up and the target is not met.
Only `statusRunView` moves into a pure function, and the summary says no other decision was split.
The `HubSlots` leave-out rules stay inside the function that does the I/O.
Whether to accept this partial result is the parent's call, not the fixer's.

### [LOW] The single-serial-template claim is false

**Location:** `internal/battencli/hubtemplates_integration_test.go:58`

**Issue:** The comment on `alphaBetaHub`, the comment at `teardownpush_integration_test.go:192`, commit `3f2519be7` and the summary's line 26 all say the serial tests copy one template.
Serial top-level tests also copy `hubforge.Shape{Anchor: "."}`, and hubforge builds each template on its first use.
So the serial phase still builds two templates.

## Rejected

- code-affected-set NIT, the inline stamp in `TestBattenIntegration_RunReconcilesTheHubBeforeAndThePairAfterCreating` duplicates the helper: that code is unchanged base code, outside the diff, and F1's fix removes the helper it would duplicate.
- code-scope LOW, the tier0 after runs were taken at `00a926db4` rather than the final commit: the summary states this and gives its ground, and `3f2519be7` changes only tier1 test files.
- code-scope MEDIUM, G2 only partly built: merged into F4 with the unmet speed target, since both are the same parent decision.
- code-scope MEDIUM, the pause-record read left unpinned: merged into F2.
