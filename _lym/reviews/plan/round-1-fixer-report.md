---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: ruling
    reason: "parent ruling: take (b), card 13 folds the TestCompute_* tests of Compute into one table whose rows each name their world and check"
  - id: F6
    disposition: ruling
    reason: "parent ruling: take (a), card 11 keeps the test and 00-overview.md records the departure from D5 as a Shared Decision"
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Plan fix, round 1

`lym loom validate-plan` passes after the last edit, with two informational findings on card 1's new units.
This round changes plan files only, so no test ran and none was red-checked.

## Changes

- F1: `00-overview.md` has a new decision, "test lines only fall", with the bar and a ceiling per card.
  Card 14 compares the totals with the bar and asks the parent when one is missed.
  The line totals at this worktree match the bar's figures.
  The ceilings are estimates from test sizes, so whether each card meets its own is unverified.
- F2: card 8 gives the `TestExitCodeOf` and `TestRunTierStrayFiles` steps their own Windows skip.
  That the moved steps still fail once their code breaks is unverified.
- F3: card 1 moves the helpers the finding names, except `runAttemptRows` and `farmRig.runFallbackCase`, and says why those two stay.
- F4: card 13 drops `TestComputeCostBreakdowns` and makes the three cost cases rows of `TestComputeCost`.
  That each moved check still fails once its figure breaks is unverified.
- F7: recounted the figures in `00-overview.md` and cards 2, 4, 5, 9 and 13 as top-level tests plus literal `Run` calls.
- F8: added the two **After:** entries on cards 11 and 14.
- F9: card 2 says the computed path's `noTests` rule in `tiers.go` stays.
- F10: card 5's `boundary` field is a `func(c *vstestCounter)` step, after a `startInvocation` call.
- F11: card 10 moves `requireSubordinateIDs` and the three constants its file also declares, and removes the file.

## Self-check

- fix-consistency, LOW, card 13's line in the Card Index was stale: fixed.
- fix-consistency, LOW, "one Compute table test" claimed the read-count tests too: fixed.
- fix-affected-set, MEDIUM, `peerLink` seeders and writers still outside the rig: fixed, card 1 moves them.
- fix-proposal, MEDIUM, `peerLink.writeHoldingFixture` and `setPolicy` stay outside the rig: fixed, same change.
- fix-proposal, MEDIUM, `strayLinePrefix` has no home once card 8 removes its file: fixed, card 1 moves it.
- fix-claims, MEDIUM, card 1's list of farm helpers was presented as complete and was not: fixed, the rest move or have a stated reason to stay.
- fix-claims, MEDIUM, card 7 cannot meet a ceiling of -15: fixed, the ceiling is -10.
- fix-claims, LOW, `runAttemptRows` was called a row body: fixed.
- fix-claims, LOW, the overview's Compute sentence claimed every `TestCompute_*` test: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- F5: the ruling asks for one table of the `TestCompute_*` tests of `Compute`, its rows naming world and check.
  Card 13 now builds `TestCompute` from per-concern row functions, and `00-overview.md` records it as a Shared Decision.
  The read-count checks stay a separate table, `TestReportReads`, as D4 asks for one test of the reads, including those that drive `Compute`.
  Parent not told separately; nothing was left undone.
- F6: the ruling asks to keep `TestGateLoadRefusal_NamesTheStepAndTheWayForward` and record the departure.
  Card 11 already kept it; `00-overview.md` now holds the Shared Decision.
  Parent not told separately; nothing was left undone.
