---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Figures
    summary: Neither the done-when bar of halving the package's git calls per tier run nor the aim of a few broad flow tests is met; the change description's own figures give a cut of about a fifth.
    fix: "This needs the parent's ruling, since no fix the fixer can reach closes the bar. The bar is the record's done-when: git calls per tier run, as lym gate report gives them, at most half the base figure. The description's base figures are 7,763 (tier1) and 9,515 (tier2), so the targets are 3,881 and 4,757. Its reachable figure is 6,307 and 7,433, measured on 3ac949ca2. Top-level tier1/tier2 tests go from 40 to 31. The description names the three landing flows as the remaining cost, about 1,960 tier1 processes, almost all of them landing code rather than fixture setup. It also says no test in internal/landingshed or internal/runpusher covers those steps over a real hub. Choice A: accept the reachable cut of about a fifth and record the shortfall as a ruling. Choice B: keep the bar, which means giving up real-hub coverage of landing steps in TestFinalizeQueue_RunsLandOverOneHub, TestParentPush_HeldLandingsSettleWithTheirDoneWrites and TestLocalLanding_FlowOverOneHub, or moving it to tier0 rows in internal/landingshed and internal/runpusher. Unverified: the reviewer did not re-measure the per-flow figures."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Figures
    summary: The after figures come from a census of 3ac949ca2, a tree with four failing subtests, so no figure describes the reviewed tree and the after count leaves out the unfinished steps.
    fix: "In _lym/landing/summary.md's ## Figures, replace the After column with a census of HEAD (cb335553a or later), one call per tier with -parallel 1, by the method of docs/research/git-call-census.md, and state that every subtest passed in that census. If no census of the final tree can be taken, label the After column as a census of 3ac949ca2 with four subtests failing, a lower bound on the final tree's count, and drop the cut-of-a-fifth figure from the bullets."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/landlocally_integration_test.go:250
    summary: The merged transient-stop step merges two itself with f.merge before Finalize runs, so nothing asserts any more that Finalize merges a run onto the first landing's owed, unpushed tip once origin answers, and the change description does not name the drop.
    fix: "Preferred: split the step back into two over pairs the runs template already holds (newRunsFixture builds one, two, three and four). Step AnUnreachableOriginIsATransientStopAndTheLandingLandsOnceOriginAnswers drops the f.merge line. After the second Call it sets tips[\"two\"] = f.primeHead() and asserts len(landings) == 2, landings[1].Run == \"two\" and landings[1].Tip == tips[\"two\"], as the base did. Step AResumeOverAParentHoldingTheWorkRecordsItsHead does tips[\"three\"] = f.merge(\"three\", f.h.PrimeWorktree()) and f.requireLands(\"three\", true), sets records[\"three\"], and asserts f.landingOf(\"three\").Tip == tips[\"three\"] and f.primeHead() == tips[\"three\"]. Point the later hold step back at three, and add three to the slug loop of AChainOfOwnTipsReadsAsOwedUntilTheParentPushes. Alternative: keep the code and add a bullet under ## Design decisions in _lym/landing/summary.md naming the dropped behaviour and why it goes. Unverified: that the restored assertions fail once Finalize's merge-after-transient-stop path breaks."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/smoke_prebootstrap_integration_test.go:312
    summary: The dropped second start over an existing status file is a loosened check whose Loosened-Check trailer gives a covering argument, not a measured cause, and the covering claims do not hold.
    fix: "Restore the second requireStartRefusedAtReedUp(t) call inside the subtest at smoke_prebootstrap_integration_test.go:314, so the start over an existing status file again asserts the reed-Up refusal, the rewritten stamp and that nothing spawned. Rename the subtest back to \"a stored record, then an existing status file, pass the check and refuse at reed Up\", and delete the added comment \"The later starts over an existing status file also refuse at reed Up.\". The one later start, in the re-seeded arras subtest, runs after dropStatus(t) and asserts only exit code 1. TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps runs over a live reed and never reaches a reed-Up refusal. Unverified: that the restored call still passes on the current tree."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#To check by hand
    summary: The change description does not name the three changed tier2 tests the latest passing verify call left unrun, nor the call that runs them.
    fix: "Under ## To check by hand in _lym/landing/summary.md, add a bullet that names TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver, TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps and TestSmokeProviderlessHubFlows as changed tier2 tests not yet run. It also names the call that runs them: lym gate test --tier 2 ./internal/loomcli -- -run '^(TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver|TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps|TestSmokeProviderlessHubFlows)$'."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md#Design decisions
    summary: The dropped test-tiers row also asserted that the lint-tiers verb passes on a clean committed tree (exit 0, ok true), which no remaining test asserts and the description does not name.
    fix: "In the test-tiers bullet under ## Design decisions in _lym/landing/summary.md, add that the lint-tiers verb's pass on a clean committed tree is no longer asserted. TestLint_ChangedTestFiles has no clean-tree row and does not drive the verb. Then reword the bullet's opening rule, \"A step is dropped only when a step of the same flow, or a named test of the package that owns the rule, asserts the same behaviour\", so that it admits the drops the bullets list as no longer asserted."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/smoke_driverstrand_test.go:118
    summary: driverShuttleConfig replaces liveness_every_n_polls without first checking the substring is there, so a template drift silently keeps the ten-poll cadence that both template users rely on avoiding, while the doc says a drift fails here.
    fix: "In driverShuttleConfig, before the liveness strings.Replace, add const livenessKey = \"liveness_every_n_polls: 10 \" and if !strings.Contains(cfg, livenessKey) { tb.Fatalf(\"shuttle config template drift: %q not found\", livenessKey) }, then replace livenessKey with \"liveness_every_n_polls: 1 \". This mirrors the timeout check above it."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/brokerrun_integration_test.go:90
    summary: The relaunch row writes a batten seed it never removes, so the reset row after it runs over a seeded pair and the test doc's claim that the pair holds no loom run is false for it.
    fix: "In the RelaunchInAPairOfAnyRecipe row's prepare, after shedrun.WriteSeed succeeds, register t.Cleanup(func() { if err := os.Remove(shedrun.SeedFile(loc, shedrun.SelfRunID)); err != nil && !os.IsNotExist(err) { t.Errorf(\"remove the batten seed: %v\", err) } }); the file already imports os. The cleanup runs at the end of that row's subtest, so the reset row again starts with no seed. Unverified: that WriteSeed writes no other file the reset refusal reads."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_drivingsurface_test.go:288
    summary: After the unreplaceable-strand resume, the test writes StateBlocked itself, so the follow-off resume's wake path now starts from test-written state rather than the state the step verbs leave.
    fix: "In the subtest \"loom resume names a status strand it cannot replace\", replace the state.UpdateJSON that forces StateBlocked. Read the status before this subtest's resume and write that same State back once the spawned driver is gone, so the follow-off resume starts from the state the three steps left. Unverified: that the step verbs leave a state the resume wakes from, and that the failed replace adds no second status strand. Neither has been seen passing, since tier2 has not run this flow."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/aheadawait_integration_test.go:8
    summary: The file header still says the goto cases are driven by the parked-run tests, which are now one test.
    fix: "Change line 8 to: // It also holds the await hub fixture and the goto cases of a parked run, which TestAwait_ParkedRunGotoLeavesItPausedThenMergesTheParentOnceItsDependencyLands drives."
---

### [BLOCKING] Neither the git-call bar nor the aim of a few broad flows is met

**Location:** `_lym/landing/summary.md#Figures`

**Issue:** The record's second done-when asks the package's git calls per tier run to fall by at least half.
The description's own table goes from 7,763 to 6,307 (tier1) and from 9,515 to 7,433 (tier2), and it says the cut is "short of the half the change aimed for".
The aim of a few broad flow tests, after 42172d7c2, is also only partly met: top-level tier1/tier2 tests go from 40 to 31.
The description argues that cutting further would drop real-hub landing coverage no other package holds.
Weighing that coverage against the bar is the parent's call, not the fixer's.

### [MEDIUM] The after figure is not from the reviewed tree

**Location:** `_lym/landing/summary.md#Figures`

**Issue:** The After column is a census of `3ac949ca2`, and the description says that tree still failed four subtests, which `cb335553a` fixed.
The improvement claim therefore rests on a tree that is not the one under review, and its count leaves out the steps that never finished.

### [MEDIUM] Finalize's merge onto an owed tip after a transient stop is no longer asserted

**Location:** `internal/loomcli/landlocally_integration_test.go:250`

**Issue:** At the base, Finalize merged run two after the transient stop, and the step asserted the landing at the new prime head on top of run one's owed tip.
The merged step pre-merges two with the test's own `f.merge`.
So only the record-its-head path runs, and Finalize's own merge over an owed, unpushed parent tip goes untested.
The description says only that one run lands through the transient stop and the resume.
That does not meet the done-when that every dropped behaviour is named.

### [MEDIUM] The dropped second start over an existing status file is an unjustified loosening

**Location:** `internal/loomcli/smoke_prebootstrap_integration_test.go:312`

**Issue:** The base subtest ran `requireStartRefusedAtReedUp` twice: once over no status file and once over the one the first start seeded.
The second call was the only one that took the existing-status branch through the reed-Up refusal, the stamp rewrite and the nothing-spawned check.
The `Loosened-Check:` trailer gives no measured cause, only a covering argument, and that argument fails.
The first start does not take the existing-status branch.
`TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` never reaches a reed-Up refusal.
The new comment's claim that later starts over an existing status file also refuse at reed Up holds for no remaining start.

### [MEDIUM] Changed tier2 tests left unrun are not named

**Location:** `_lym/landing/summary.md#To check by hand`

**Issue:** The round's unrun-tests line names three changed tier2 tests that no passing verify call has run.
The description says only that no full tier1 or tier2 run of `cb335553a` has run, and names neither those tests nor the call that runs them.
Two of the merged flows, the runs-strand start after the llm-seeded start and the stand-in scenarios on one pair, are new orderings that only these tests check.

### [LOW] The clean-tree pass of lint-tiers is dropped unnamed

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** The dropped `ACleanTreeSucceedsAndBaseLintsTheCommittedBreak` row also asserted the verb's worktree-form pass on a committed tree.
The description names only its `--base` half.
The description's own rule for dropping steps also contradicts the two bullets that admit a verb path is no longer asserted.

### [LOW] The liveness replacement is unguarded

**Location:** `internal/loomcli/smoke_driverstrand_test.go:118`

**Issue:** The doc says the substring is asserted present before it is replaced, but only the timeout key is checked.
After this diff, the driver-bootstrap test depends on the liveness cadence through the shared template.
A drift would make that test wait ten polls without failing.

### [LOW] The relaunch row's seed leaks into the reset row

**Location:** `internal/loomcli/brokerrun_integration_test.go:90`

**Issue:** The merged table runs the reset row after the relaunch row, whose batten seed stays on disk.
The reset refusal is then checked over a seeded pair, which the test's doc says holds no loom run.

### [LOW] The follow-off resume starts from test-written state

**Location:** `internal/loomcli/smoke_drivingsurface_test.go:288`

**Issue:** The folded unreplaceable-strand step forces `StateBlocked` after it kills the spawned driver.
So the follow-off resume's proof of the wake path now rests on a state the test wrote, not one the verbs produced.

### [NIT] Stale header mention of the parked-run tests

**Location:** `internal/loomcli/aheadawait_integration_test.go:8`

**Issue:** The header names the parked-run tests in the plural, but the merge left one test.

## Settled focus points

- The headroom rows: `internal/pattern`'s `TestHeadroom` holds rows for growth past the size a merge left and for a merge that left the overview above or below the line.
  `internal/loomshed/gates_test.go` holds `PatternLinesReplacingBulletsAtEqualSizePass` for the plan gate.
  The named covers exist; the `validate-plan` side of the equal-size row is named as dropped.
- The committed-break row: `TestLint_ChangedTestFiles`'s `AgainstAnOlderBase` row asserts the committed break. The clean-tree pass is F6.
- The once-per-head mail: with `reviewWakes` at 3 and the head cleared at sleep 1, `wantGates: 2` still pins one gate and one mail per head over the later wake.
- The board-push, paused-guard, note-filer, beam-member, origin-record heal and drift recapture moves keep their assertions word for word over the shared fixtures, and no earlier step's state satisfies them vacuously.
- Loosened-Check on the broker-run test: the relaunch row asserts what the deleted test asserted, and every other row still has its `wantAnyOf`, so nothing is loosened.

## Rejected

- The failed-removal phase passes vacuously when run alone through `-run` (code-correctness, NIT): the flow's phases are documented to run in order over one hub, and running one phase alone is not a supported mode.
- The aim being only partly built (code-scope, MEDIUM): folded into F1, since the same parent ruling settles both.
- The bad-reed comment's false claim (code-affected-set, LOW): folded into F4, which removes the comment along with the loosening.
