---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-tests
    location: internal/driftcli/wiring.go#gitFacts
    summary: The D3 criterion's capture through the detached child is untested; no test drives gitFacts or lym drift capture-child after the merge, though Delivers names the criteria's tier1 tests
    fix: "Add a tier1 test (tiergate.Require(t, 1)) in package driftcli, beside capture_integration_test.go, over a hubforge hub set up as newAwaitHub does in internal/loomcli/aheadawait_integration_test.go: push the prime to origin, commit a landed commit on the bare origin's parent branch only, so the local parent stays behind, fast-forward the pair's code HEAD to that tip, and write a merge record with landingshed.WriteMergeRecord at landingshed.MergeRecordPath(loomengine.LoomScratchDir(location)) whose MergedTip is that tip. Assert that (&worktree{location: location, paths: driftengine.NewPaths(location.AnchorPath())}).gitFacts() returns that tip as the branch point. Where capture_integration_test.go already starts the detached capture child, also run that capture at a running Drift-Baseline status and assert it passes. Unverified: whether capture_integration_test.go drives the detached child; read it first and reuse its setup if it does."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/shedrecipe/entries_dependencyawait.go:65
    summary: The new refusal of an unknown phase value names a way forward but no test reaches it, which PATTERN-refusal-way-forward requires for a new refusal in an internal/shed* package
    fix: "Add a test in internal/shedrecipe, for example TestDependencyAwaitEntry in a new entries_dependencyawait_test.go modelled on TestAheadCheckEntry in entries_aheadcheck_test.go. It builds dependencyAwaitEntry with Config{\"phase\": \"during-plan\"} over newTestEnv(t) with a landing env (withLanding, as conformance_test.go uses) and asserts that the error holds \"way forward: set it to\" and both phase values. Add a row with the phase key missing as well."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battenshed/innerrun.go:514
    summary: Run-Shed samples the progress record only after Spawn returns, so a yield write the child makes before that sample is absorbed into respawnStatusTime and never counts as progress; the new test drives only the favourable order
    fix: "In innerrunProducer.Call, read the progress record's time before p.deps.Spawn(ctx) when respawning (recordBefore, err := p.deps.ChildProgress(), returning its error as progressTime does). After the spawn, set p.respawnStatusTime to the later of statusModTime(statusPath) and recordBefore, not progressTime(baseline). The status file's bootstrap write is still absorbed, and any record write made after the spawn started counts. Update the respawnStatusTime field comment to match. In innerrun_respawncap_test.go, add a row whose h.deps.Spawn fake itself calls writeProgress with a time later than every earlier write, so the child writes during the spawn. Assert that spawns exceed respawnCap across respawnCap+3 passes with no other write."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomshed/dependencyawait.go#Call
    summary: D5 step 1 clears B's plan-ahead mark when no plan-ahead record exists, but the after-plan row returns Done on an absent record without clearing it
    fix: "In dependencyAwait.Call's !found branch, when p.phase == DependencyAwaitAfterPlan, call p.deps.SetAheadOf(nil) and return its error wrapped as the settled branch does, then return Done. boardengine.Board.SetAheadOf commits nothing when the mark is already empty (writePushed skips an unchanged store). In TestDependencyAwait_Call_IsDoneAtOnce, change the row 'no record after the plan' to want SetAheadOf [][]string{nil}, and keep 'no record before the plan' at none."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit
    summary: Nothing tests that settledGuard composes the Ahead-Check arm; removing aheadCheckGotoGuard from composeGotoGuards passes every test, though the D2 criterion is that a goto to Ahead-Check is refused
    fix: "Extend TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit in internal/loomcli/aheadawait_integration_test.go to build the run's whole guard, not only the arm: a loomCLI{location: a.location, routing: ..., parentCodeDirt: ...} as finalizeguard_test.go builds one, calling its settledGuard(). After the own commit, assert that guard(loomshed.NameAheadCheck) refuses with the Plan-Write goto. Unverified: whether settledGuard's other arms read anything this hub lacks; the parentCodeDirt stub there admits Finalize's arm."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/parentmerge.go#BranchPoint
    summary: An undecodable merge record is a hard error in BranchPoint, so pairMergeBase, gitFacts and the Ahead-Check goto guard fail with no way forward, where readMergeBefore and taskMergeBase read a damaged record as absent; TestBranchPoint's doc also claims an unreadable-record row it lacks
    fix: "In BranchPoint, when ReadMergeRecord returns an error, log it with logger.Warn (landingshed already imports internal/logger in parentalign.go), naming recordPath and the cause, and return mergeBase(), as readMergeBefore does. Update BranchPoint's doc comment. In internal/landingshed/parentmerge_test.go, add a TestBranchPoint row that writes undecodable bytes to the record path and wants the merge base. Make the test's doc comment say so."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_dependencyawait.go#dependencyAwaitEntry
    summary: Once the merged-tip mark is committed, a merge record lost from the untracked loom scratch dir makes AlignTip fail on every resume with no way forward
    fix: "In dependencyAwaitEntry's AlignTip closure, read the record with landingshed.ReadMergeRecord(landing.MergeRecordPath). When it is not found, write landingshed.MergeRecord{ParentBranch: landing.ParentBranch, MergedTip: tip, AlignedTip: tip} with landingshed.WriteMergeRecord. Otherwise call landingshed.SetAlignedTip as now. Add a TestDependencyAwait-style row in internal/shedrecipe, or a tier1 subtest, that removes the merge record after a merged-tip mark and asserts the row settles."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/parentmerge.go#MergeParent
    summary: MergeParent skips Parent-Align's clean-tree check before the merge, so a dirty task tree reaches the resolver and fails as a bare error instead of a Stuck naming the dirty paths
    fix: "In MergeParent, after newPreMerge(deps).clear and before newResolver, run reason, err := newVerifyGate(deps).clean(producer, \"before the merge-in\"); return \"\", reason, err when either is set. newVerifyGate copies deps' dirty-path reader, and a nil one checks nothing. Update the MergeParent and landingshed doc.go wording on what the step runs."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/battencli/dobbynotice.go:106
    summary: The dobby notice's RespawnCapReached call passes the status file's time alone, so it ignores the progress record that Run-Shed now counts as progress
    fix: "In the dobby notice reader, stat loomengine.PlanAheadRecordPath(taskLocation), reading an absent file as the zero time, and pass the later of that and info.ModTime() to battenshed.RespawnCapReached. Update RespawnCapReached's doc comment to call the parameter the later of the status and progress record times."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/innerrun.go:177
    summary: The respawn comments still say only a status-file write resets the count and that respawnStatusTime is the status file's time
    fix: "Reword the comments on respawns and respawnStatusTime (innerrun.go:176-177) and on respawnCap (innerrun.go:182-183) to name a write to the status file or the child's progress record. Reword the matching memory-field comments and the RespawnCap and RespawnCapReached doc comments in innerrun_memory.go (about lines 78-79 and 200-209) the same way."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit
    summary: The guard's admission after a merge, with HEAD holding upstream commits the local parent lacks, is untested, and that is the case the branch-point choice rests on
    fix: "In TestAheadAwait_OverRealHub, after the subtest 'the branch point is the merged tip', add a subtest asserting aheadCheckGotoGuard(codeBranchHoldsOwnCommit(a.location))(loomshed.NameAheadCheck) admits with no error, while the local parent is still behind the merged tip."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_RefusesAMergeOfTheTasksOwnWork
    summary: The refusal rows cover one kind each and assert neither a mixed set nor the owed row's way forward taken from the failed-push record
    fix: "Add a row arranging both an own task commit and an unpushed parent commit, wanting both the own and the parent-held clauses. In the owed row, also assert that the reason holds fabricengine.FailedPushWayForward of the recorded failure."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_OverRealHub
    summary: Nothing asserts the merge record MergeParent writes beyond its merged tip, including the earlier aligned tip it keeps
    fix: "In the subtest 'once the dependency lands it merges the upstream tip and settles', read the merge record and assert TaskHead equals forkPoint, MergeCommit equals landed, ParentBranch equals a.parentBranch and UpToDate is false. For the kept aligned tip, add a tier0 or tier1 row that seeds an earlier record with an AlignedTip, runs MergeParent, and asserts it is kept before SetAlignedTip runs."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/wire.go:1380
    summary: The ChildProgress wiring has no test of the path it reads or of its absent-worktree and absent-record cases
    fix: "Add a battencli test that wires a hub with a task worktree, writes loomengine.PlanAheadRecordPath(taskLocation) with a set modification time, and asserts that ChildProgress returns that time. With the record absent it should return the zero time. Unverified: whether battencli's existing wiring tests expose the built InnerRunDeps; read wire_seams_test.go for how it reaches the seams."
---

### [BLOCKING] The detached capture child after the merge is untested

**Location:** internal/driftcli/wiring.go#gitFacts

**Issue:** The D3 acceptance criterion says Drift-Baseline's capture after the merge passes "through the detached child as well as in this process, with the local parent branch behind origin too".
The entry's Delivers names "the tier1 tests the two criteria name".
The tier1 test drives only `pairMergeBase` and `CheckMainCapture` in process.
The detached `lym drift capture-child` reads its branch point through `gitFacts`, and no test reaches it.
The change description admits the gap under "Not covered here".

### [BLOCKING] The unknown-phase refusal has no reaching test

**Location:** internal/shedrecipe/entries_dependencyawait.go:65

**Issue:** `dependencyAwaitEntry` refuses a phase other than `before-plan` or `after-plan` with a `way forward:` clause.
PATTERN-refusal-way-forward binds `internal/shed*` and requires a new refusal to land with a test that reaches it and asserts its message.
The only test use of the key is the conformance minimal entry, with a valid value.

### [MEDIUM] Run-Shed loses a progress write that lands before its post-spawn sample

**Location:** internal/battenshed/innerrun.go:514

**Issue:** `Spawn` runs `lym loom start --no-wait` with `cmd.Run` (`internal/battencli/wire.go:1584`).
The start hands off to a detached driver, which runs Ahead-Check and rewrites the plan-ahead record.
`respawnStatusTime` is then set to the later of the status and record times, read after `Spawn` returns.
A record write that lands before that read is treated as part of the respawn, so the next Call sees no newer write and counts toward `respawnCap`.
The round-3 requirement is that the run is re-called until `snapshot_wait_min` passes.
The new test moves the record's time forward only after each pass, so it never drives the losing order.

### [MEDIUM] Dependency-Await leaves the plan-ahead mark set when no record exists

**Location:** internal/loomshed/dependencyawait.go#Call

**Issue:** D5 step 1, which the entry builds, reads: "With no plan-ahead record, or one marked settled …, the row clears B's plan-ahead mark when it is still set and is Done."
The `!found` branch returns Done in both phases without clearing it.

### [MEDIUM] The Ahead-Check arm of the whole goto guard is untested

**Location:** internal/loomcli/aheadawait_integration_test.go#TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit

**Issue:** `settledGuard` composes `aheadCheckGotoGuard` between the Finalize and settled-segment arms.
The tier1 test builds the arm alone, and the whole-guard rows in `finalizeguard_test.go` cover Finalize and a settled review row only.
A regression that drops the arm from the composition passes every test.

### [LOW] An undecodable merge record now blocks every branch-point read

**Location:** internal/landingshed/parentmerge.go#BranchPoint

**Issue:** `BranchPoint` returns `ReadMergeRecord`'s error.
`pairMergeBase` and `gitFacts` read no merge record before this diff.
So a damaged record now fails the drift capture precheck, Drift-Await, the drift verbs and the Ahead-Check goto guard with an error that names no way forward.
`readMergeBefore` and `taskMergeBase` read a damaged record as absent.
`TestBranchPoint`'s doc comment claims an unreadable-record case that no row drives.

### [LOW] A lost merge record after the merged-tip mark stalls every resume

**Location:** internal/shedrecipe/entries_dependencyawait.go#dependencyAwaitEntry

**Issue:** The merged-tip mark lives in the tracked plan-ahead record, and the merge record lives in the untracked loom scratch directory.
When the merge record is gone on re-entry, `SetAlignedTip` returns "no merge record" on every pass.

### [LOW] MergeParent runs no clean-tree check before the merge

**Location:** internal/landingshed/parentmerge.go#MergeParent

**Issue:** Parent-Align checks the task tree is clean before its merge-in and halts naming the dirty paths.
`MergeParent` skips that check, so dirt reaches the resolver, where it is carried along or surfaces as an error with no way forward.

### [LOW] The dobby's respawn-cap notice ignores the progress record

**Location:** internal/battencli/dobbynotice.go:106

**Issue:** `RespawnCapReached` still compares the memory's respawn time with the status file's time alone, while the row now resets the count on a progress-record write.
The two readers of one count disagree.
The notice can name the cap at a moment the row would respawn.

### [LOW] Respawn comments still name the status file alone

**Location:** internal/battenshed/innerrun.go:177

**Issue:** The comments on `respawnStatusTime`, `respawnCap` and the memory record's fields say only a status-file write resets the count and that the stored time is the status file's.
The `Call` doc comment was updated, and these were not.

### [LOW] The guard's admission after a merge is untested

**Location:** internal/loomcli/aheadawait_integration_test.go#TestAheadCheckGotoGuard_RefusesOnceTheCodeBranchHoldsItsOwnCommit

**Issue:** The change description's design decision is that the guard judges own commits against the branch point, so a HEAD holding merged upstream commits is admitted.
No test drives a goto guard read after the merge.

### [LOW] The refusal rows assert neither a mixed set nor the owed way forward

**Location:** internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_RefusesAMergeOfTheTasksOwnWork

**Issue:** Each row arranges one kind of commit, and the owed row asserts only "forked from the owed landing" and "lym loom resume", never the failed-push record's own way forward.

### [LOW] MergeParent's merge record fields are unasserted

**Location:** internal/loomcli/aheadawait_integration_test.go#TestAheadAwait_OverRealHub

**Issue:** The test checks `MergedTip` and the `AlignedTip` that `SetAlignedTip` rewrites afterwards.
It never checks `TaskHead`, `MergeCommit`, `ParentBranch` or `UpToDate`, or that an earlier aligned tip is kept.

### [LOW] The ChildProgress wiring is untested

**Location:** internal/battencli/wire.go:1380

**Issue:** The wiring only passes the seam test's non-nil check.
If it read a wrong path, Run-Shed would treat no write as progress and the requirement would fail with no test noticing.

## Rejected

- code-scope F2: the settled-record branch with a plan amendment record routes to step 8, which the entry leaves to dependency-await-realign ("Until dependency-await-realign lands, Dependency-Await after step 3 marks the record merged and settled, sets the aligned tip and is Done"); with no step 8 nothing writes the amendment state that branch serves.
- code-scope F4: the D2 criteria are plan-ahead-check's, whose record this entry takes. The park on a wait verdict is driven at tier1 and the wait verdict past respawnCap at tier0, which the entry asks for, so chaining the two is no gap.
- code-correctness F3: the same defect as F6 at a second site; F6's fix removes it.
- code-affected-set F1's MEDIUM severity: lowered to LOW in F9. While writes continue, the row resets the count to zero before each respawn. So the memory reaches the cap only after respawns with no write, and a driverless child makes no later write, which leaves the disagreement a narrow window.
