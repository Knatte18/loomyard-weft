---
verdict: BLOCKING
findings:
  - id: F12
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/00-overview.md:56"
    summary: "Card 7 (_lym/plan/07-red-first-flow.md) meets its ceiling by removing the two TestGateRedFirst cases that write calc/calc_test.go, so the kept case AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage runs one package's tests and passes without checking the per-package split, against the overview's rule that no ceiling is met by dropping a check its card keeps; card 11 deletes TestTestsByPackage_* on that case's cover"
    fix: "In 07-red-first-flow.md, add to the Intent: the kept case AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage calls writeTest(\"TestTwoIsTwo\", \"\\tif Two() != 2 {\\n\\t\\tt.Fatal(\\\"Two() != 2\\\")\\n\\t}\\n\") before its run, the call the removed green case makes, because it and the two cases after it start from the calc test file the removed cases wrote. Keep the two removals and the ceiling. That the kept case then fails once testsByPackage (redfirst.go:401) returns one group is unverified: no run was made."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "Settled by the added entry titled \"F5: one Compute table test\"; card 13 plans TestCompute, and D4's own read-count clause carries TestReportReads."
  - id: F6
    status: resolved
    answer: "Settled by the added entry titled \"F6: keep the gateLoadRefusal way-forward test\"; card 11 keeps the test and 00-overview.md records the Shared Decision."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
---

# Plan review, round 2

The eleven prior findings are resolved.
One new BLOCKING defect remains.

### [BLOCKING] Card 7 empties the kept cross-package red-first case

**Location:** `_lym/plan/00-overview.md:56`; the site to change is `_lym/plan/07-red-first-flow.md`.

**Issue:** The cases of `TestGateRedFirst` run in order over one working tree.
`calc/calc_test.go` is written only by `writeTest`, in `ATestThatFailsOnTheBaseExitsZeroNamingIt` and `ATestThatPassesOnTheBaseExitsWithTheGreenCode`
(`internal/gatecli/redfirst_integration_test.go`).
Card 7 removes both.
The next case, `AChangedTestDoesNotRunUnderItsNameInAnotherTargetPackage`, then has one changed test, `other.TestOther`, and no `calc` test.
It exits green whether or not `testsByPackage` splits by package.
Card 11 deletes the only other test of that split, naming this case as its cover.

The defect was in card 7 before round 1's fixes, and card 7 is not in the changes file.
It is located on the overview's new line-ceiling decision, a changed hunk that it breaks.

## Focus verdicts

Points below BLOCKING are listed for the parent and are not findings of this incremental round.

- **Uncarded tests (D4, D5):** not fully settled by the plan.
  - D4 asks for one-assert tests to be folded or deleted, and no card judges, for example, `TestNewFarmPairing`, `TestLocalPickLineOfAFarmWithNoSlotNamesNoWait` or `TestExecutionRunsTheAttemptThroughTheExecutor`.
  - No card judges the existing steps of `TestGateTest_LiveFlowsOverOneHub`, `TestGateTest_FailureAndObserverFlows` or the detached front life cycle, though D4 asks for each kept flow to be cut.
  - `TestBudgetFindings_OverAHubsBranches`, `TestGreenRunRecordPass` and `TestGreenRunSubtract_InertCarry` stay top-level `tier1` tests, and the overview records only two such departures.
- **Deletions and covers (cards 11, 14):** one cover fails, the finding above.
  - `TestRunRedFirst_RefusesAMissingGateKeyWithAWayForward` is the one test found reaching the missing-`--gate` refusal, and the header of `redfirst_test.go` names that refusal.
  - Outside cards 11 and 14, card 3 removes the only step found running a marked key with explicit targets, which is what prints `narrowedLine` in `markedScope`.
  - Card 10 removes the only scripted row asserting that a shortage in the local rerun reaches `runEnd.shortage`.
- **Moved bodies (cards 8, 10):** no defect found in skips, parallel and `Setenv` use, heavy-tree holds or build constraints.
  Card 8's ImpactSummary says ten flow steps where its Intent lists nine.
- **Rig completeness (D3):** the helpers round 1 named are moved or given a reason.
  `writeSenderRecord` and `writeFarmMachineRecord` stay in their test files; they write machine records, not gate config.
  Card 12 says `fake_test.go` holds every run builder, but `tapestryRun` and `stopRun` stay outside it.
- **Line goal (D1):** the overview gives a ceiling per card.
  They net to a cut for `internal/gatecli` and to zero for `internal/reportengine`.
  They are estimates, and card 14 checks the totals.
- **Test counts:** the figures for cards 2, 4, 5, 9, 11 and 13 match a recount.
