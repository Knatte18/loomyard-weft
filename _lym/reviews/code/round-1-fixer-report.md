---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed full restructure of battencli is not built. The dobby readings test of a parked run's slot now copies the one-pair template for one of its five runs, and the description records, per remaining heavy test, why it stays with its census count. The review itself allows a test left as it is when the description says why, and its fix left open whether any other listed test holds a foldable verb run or a shared start state. Read: TestBeamLanding builds six beams of distinct slugs and parents; TestReviewTask adds its pair over an origin branch; TestNoticesReachDriversParent adds one member pair; the batten rows and TestWorktreeCreate_ForksFromTheBeam are code-under-test git, a pure-core split the study recommends separately. A registered template that only one of them copies would cost its build besides."
  - id: F2
    disposition: fixed-differently
    reason: "Took the review's second option: the description states under the fabriccli bullet why the three scenarios keep their verb runs. Read all three: each run starts from a state its step sets up, such as an origin-only branch, an unreachable origin, a raw worktree or a conflicting branch, and asserts its own result; the one rerun, unwire after its dry run, asserts the apply."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The figures (21, 65, 127) have no run behind them in the censuses read, so they are dropped, as the finding's fallback names, and the three-copy rule is stated without them."
  - id: F8
    disposition: fixed
---

# Fixer-report, code review round 1

## What changed

- `internal/battencli/dobbyruns_integration_test.go` (F1): the test of what a parked run's slot rests on copies the one-pair shape.
  Its run `pair`, the template pair's slug, replaces the run `working`; the other four runs still add their pair.
  Red-checked: `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` failed on the `pair` row's `childDriving` with `view.ChildDriving` forced to false in `internal/battencli/dobbyreads.go`; restored, and `git status` showed that file clean.
- `internal/fabriccli/hubmutation_integration_test.go` (F3, F8): the push-and-unwire step ends with `remove` of the unwired pair on its own copy, exit 0 required.
  The file header says the steps share one hub but for that step.
  Red-checked: `TestCommand_HubMutationScenario/PushAndUnwireATaskPair` failed at the new check with the `remove` verb in `internal/fabriccli/fabric.go` made to return an error; restored, and `git status` showed that file clean.
- `internal/fabriccli/mergescenario_integration_test.go` (F8): the header says every step but the target-pair step shares one hub.
- `internal/fabriccli/anchor_integration_test.go` (F5): the header and the `TestCommand_Anchor` doc describe a hub per pair move, with `sub/` tracked on the prime for prime moves and on the pair's warp for pair moves.
- `internal/fabriccli/removelanding_integration_test.go` (F6): the `TestCommand_RemoveScenario` doc names `landedPairHub` and the one copy the settling and the owed landing share.
  The review's location line (470) is past the file's end; the doc sits at line 104.
- `docs/research/test-git-call-sources.md` and `docs/research/README.md` (F1, F4): the outcome names the dobby readings test, says it was not measured, and says the code-under-test share of both `internal/battencli` and `internal/fabriccli` stays open.
- `_lym/landing/summary.md` (F1, F2, F3, F7): the description keeps the hub-mutation step's remove, states why the three code-heavy fabriccli scenarios keep their verb runs, adds the battencli table of tests that stay with their before-census counts, notes that the measured table predates the dobby change, and drops the unsourced cost figures.
  `lym loom validate-description` answered ok.

Gate: `lym gate test --guards ./internal/battencli ./internal/fabriccli` passed tier0, vet and the guards, and `lym gate test --tier 1` over both packages passed 1643 of 1643 after the restores.
Commits: 4efe57576 (F1, F2, F3, F4, F7, F8), 505b3d208 (F5), 07b825d21 (F6).
The description file lives under `_lym` and is not committed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.
- No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
