---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:30
    summary: The Left as they are section omits TestViewBoard_AppliesEachWriteKind and TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds, which each copy a hub of their own and are not folded.
    fix: "In _lym/landing/summary.md, widen the last bullet of ## Left as they are so it also names the board-write test and the farm test, `TestViewBoard_AppliesEachWriteKind` and `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds`. Like the serve and dev-open tests, each builds a hub and no pair, so merging them would save about one git call each."
---

### [LOW] The change description does not account for the board-write and farm tests

**Location:** `_lym/landing/summary.md:30`

**Issue:** The board entry asks the change description to say where a fold sheds little.
`## Left as they are` explains the hub builds of `TestListHubs`, `TestRunPanels_ShowARunsRowsAndRecords`, the serve test and the dev-open test.
It says nothing about `TestViewBoard_AppliesEachWriteKind` (`boardwrites_linux_integration_test.go:32`) or `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` (`farm_linux_integration_test.go:82`).
Each of those copies a hub of its own and seeds no pair, so leaving them apart is right, but the description does not say why.

## Verdicts on the focus directive

- Fold isolation: the inbox steps start from a fresh state for everything they assert.
  Their server has its own state home (`actions_linux_integration_test.go:192`), so the zero and one outcome counts cover only their own posts.
  The header steps put the level back to halts (`header_linux_integration_test.go:264`) and release the board lock on both paths.
  They leave the tenting file at false and mode 0644.
  The header server stays up but idle until cleanup.
  The inbox count of 1 is read before the asks are recorded.
  Not a defect.
- Kept rules: every assertion, the non-enforcing kernel branch and the `tiergate.Require` and `t.Parallel` calls of both former tests are kept.
  Both former tests are reached from the new one.
  A `t.Errorf` in the header steps ends the flow through the `t.Failed()` guard, and a `t.Fatal` ends it directly.
  Not a defect.
- SkipPush in `seedRun`: the view reads origin only behind `inputs.OwnedElsewhere` (`internal/viewcli/runs.go:82-83`, `:105-106`), so the new comment holds.
  The one owned run, in `TestListHubs`, commits, pushes and fetches on its own (`hubs_test.go:94-99`).
  Under `AddOptions`, SkipPush changes nothing else outside the `AdoptLocal` path.
  Not a defect.
- Scope: the board-write, farm, serve and dev tests each build one hub and no pair, and `TestListHubs` and the run-panel test need run states that would clash.
  No fold that clearly cuts cost was missed. The description gap is F1.
- Measure: the description gives 493 to 320 processes, 482 to 309 git calls and 12 to 11 top-level tests.
  `lym gate report` package_costs gives a tier2 baseline of 493 and 482 for `internal/viewcli`, and a latest tier2 run on septim of 320 and 309.
  The package now holds 11 top-level tests apart from `TestMain`.
  Not a defect.

## Rejected

- The measure paragraph does not name tier2 or the farm host: rejected, since its figures match the tier2 baseline and the tier2 farm run that `lym gate report` shows, and the board entry asks only that the figures be stated.
