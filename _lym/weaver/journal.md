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
