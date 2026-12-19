## Batch 01-gatecli-rig, attempt 2

Card 1 is committed. internal/gatecli's test lines after it are 25301, the same as at the merge base ee8554667, so later cards' ceilings count from there.
The before figures are in .scratch/test-cut-gate-report-figures.md (not committed).
The portable rig is internal/gatecli/rig_test.go; the Linux farm rig and farm helpers are in farmrun_integration_linux_test.go.
The card gate does not run the farm and .NET tests marked for other keys; after a change to their rig, run them with the -run filter the gate names (they passed after card 1).
The farm runs can wait several minutes for slots.

Reads:
- `internal/gatecli/rig_test.go`: gate runners, scenarioHub, scopesHub, detachRig, fixture seeders, requireSlotsFree, setGateKey
- `internal/gatecli/farmrun_integration_linux_test.go` lines 110-720: farmRig, newFarmRig and the farm helpers moved from the other farm files (dotnetFarmRig, peerLink setup methods, sshPairing, runTierShell, runBuildShell)

## Batch 02-tier-share-rules, attempt 1

Cards 2, 3, 4 and 6 are committed, and the batch gate passed.
internal/gatecli's test lines fell by 113 net over these cards (git diff --numstat 5c26fdebb 8b777aecf).
`lym gate baseline raise` takes the import path (github.com/Knatte18/loomyard/internal/gatecore), not the directory; the rise for card 2 is stated.
The card gate runs a comment lint with a cold fixer that may rewrite a comment in the uncommitted diff, so read `git status` before committing.
A card gate that outlasts about four minutes answers done: false; run the same command again.
The card gate skips TestGateTest_DotnetFixture; it passed after card 6 under `lym gate test --tier 1 ./internal/gatecli -- -run '^(TestGateTest_DotnetFixture)$'`.
The farm tests the gate names as not run were not run, since no card of this batch changes their rig.

Reads:
- `internal/gatecli/cli_test.go`: TestCallRefusals, the one table of CLI refusals
- `internal/gatecli/testtargets_test.go`: the target tests: list rendering, path reading, marked scope targets and {test_targets}
- `internal/gatecli/budget_test.go` lines 54-499: TestBudgetJudgment rows of the budget and cost judgment
- `internal/gatecli/budget_integration_test.go` lines 203-319: TestGateTest_PackageBudget after the cut
- `internal/gatecore/scope_test.go`: tier0 tables of the scope decisions, TestDecideFilteredShare included

## Batch 05-reader-tables, attempt 1

Cards 5, 7 and 8 are committed, and the batch gate passed.
internal/gatecli's test lines fell by 184 net over these cards, and stand 297 below the merge base ee8554667.
Card 8 says ten flow steps; its own list and the code hold nine (eight in TestGateTest_LiveFlowsOverOneHub, one in the front life cycle).
The card gate runs a comment lint with a cold fixer that rewrites long comment lines in the uncommitted diff; rerun the gate after it.
A cold fixer reply printed under a passing gate run can describe an earlier failed run; judge by the run's own lines.
The farm on septim briefly refused the hub (lym build mismatch) during card 8; a later rerun of the same command passed.
TestNextestJUnitContract skips for lack of cargo on both machines.
The farm and .NET tests the gate names as not run were not run, since no card of this batch changes their rig.

Reads:
- `internal/gatecli/trx_test.go`: TestReadResultFiles, the one table of the TRX and JUnit readers, and TestResultsArgsRefusal
- `internal/gatecli/test_integration_test.go` lines 610-700: the head of TestGateTest_LiveFlowsOverOneHub; its last steps are the moved narrow tier1 tests
- `internal/gatecli/carddependents_integration_test.go`: TestCardPackageReach, the one table of the go list reads

## Batch 09-farm-tier0-tables, attempt 1

Cards 9 and 10 are committed, and the batch gate passed. internal/gatecli's test lines stand 448 below the merge base ee8554667.
The farm on septim refused the hub twice with a lym build mismatch after a landing; a rerun after the release reached septim passed.
The card gate skips TestPeerLinkFlows; it passed, both subtests, with TestFarmPair and TestFarmLeaseFlowsOnOneLiveFarm under
lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestPeerLinkFlows|TestFarmPair)$'.
TestFarmListenerLifeCycle, TestFarmWorktreeFlowsOnOneLiveFarm, TestGateTest_DotnetFixture and the .NET farm fixture run were not run; no card here changes their rig.
farmlink_integration_linux_test.go is gone; its own-user flow is a subtest of TestPeerLinkFlows in farmpeerlink_integration_linux_test.go.
docs/research/finalize-webster-gate-time.md still names TestAnOwnUserRunnerTakesRunsOverThePeerLink, left as that study's measured record.
No scripted fallback row sets fallbackCase.wantShortage any more; the field and its comparison remain.

Reads:
- `internal/gatecli/farmchoice_test.go`: TestPlacement, the one table of placeTier, placeRun and placed, with the farm leaser fakes above it
- `internal/gatecli/farm_test.go`: TestListener, the one table of the listener leaser, rereadListenerConfig and listenerDrainCause
- `internal/gatecli/farmpeerlink_integration_linux_test.go`: TestPeerLinkFlows and the peerLink steps

## Batch 11-gatecli-deletions, attempt 1

Cards 11 and 12 are committed, and the batch gate passed.
internal/gatecli's test lines stand 582 below the merge base ee8554667; its test count fell by seven in card 11.
The card 11 redundancy run completed; every candidate it listed is one the card deletes or names as kept.
internal/reportengine's test lines fell by 6 net in card 12 (ceiling +10).
The farm on septim refused the hub during card 12 (lym build mismatch), so its card gate and the batch gate ran with `--host auto`,
which placed every tier on this machine; hub config is unchanged.
The farm and .NET tests the gate names as not run were not run, since no card here changes their rig.
Every timing and cost row now builds its run with world.taggedRun; fake_test.go holds every run builder.

Reads:
- `internal/reportengine/fake_test.go` lines 404-460: the run builders world.taggedRun, wakeRun, motifRun, exactRun and fullRun

## Batch 13-reportengine-tables, attempt 1

Card 13 is committed and the batch gate passed. internal/reportengine's test lines rose by 8 net in card 13 (ceiling +20)
and stand at 6296 by wc before the cold fixer's comment edits, against 6294 at the merge base; card 14 must cut at least 30.
The first gate run failed once on a farm lym build mismatch and then passed; the cold fixer rewrote long comment lines in
cost_test.go and runs_test.go, which are in the commit.

Reads:
- `internal/reportengine/report_test.go`: computeCase and TestCompute, which concatenates the per-concern row functions
- `internal/reportengine/runs_test.go`: selectionCases, readCase, TestReportReads and battenReadCases

## Batch 14-reportengine-deletions, attempt 1

Card 14 is committed and the batch gate passed. Every line and count bar is met; D7's before and after figures are in
.scratch/test-cut-gate-report-figures.md (not committed), for the change description.
Test lines: gatecli 25301 -> 24719, reportengine 6294 -> 6254. Top-level tests: gatecli 205 -> 169, reportengine 29 -> 15.
gatecli tier1 on neve: git calls 2846 -> 2774, processes 3140 -> 3062; skipped 3 both times. No parent commit was merged.
The after run printed a tier1 time-budget notice for gatecli (60s budget) that it marked unconfirmed and no finding.
TestRenderTimingMarkdown still addresses cells by column name, since that is the only way to read each filled value.

Reads:
- `.scratch/test-cut-gate-report-figures.md`: before and after figures for the change description, and the redundancy run's result
