---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The deadline is renewed only when a pusher is killed at or past it, not on every pusher kill as proposed. Renewing on every kill lets pushers that keep appearing under the root hold the cleanup open, so a plain process left running is never killed (self-check, fix-proposal lens). The narrower renewal still closes the review's case: a pusher first seen past the deadline gets a full patience before the killed-only check."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed text says the study's six are the six folded here. The study names none of its six (report.md:386) or its seven (report.md:425), and its notice tests sit in a row of their own (report.md:391), so that identity cannot be shown. The bullet now says the group table says six, the redesign step says seven, the study names none, and this change folds six: the four wire seams and the two notice tests."
  - id: F6
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit 8cbbc96cb, and 5f14396b7 for the study's outcome line).
  The removed scenarios return as later steps of `TestParentPush_FlowOverOneHub` in `internal/loomcli/parentpush_integration_test.go`, each over pairs it adds with `f.addRun`.
  The restored steps are `ALandingNoEntryRecordsIsRefusedAtFinalizeAndRecordedAgainPastIt`, `ALandingOnOriginWhoseEntryWasPrunedIsSettledAndARecordedLandingOfASettledRunRecordsNothing` (with the done run from the adoption step), `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`, `AFailedHandOverIsRecordedAndMadeAgain`, `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` and `ALandingOfADoneRunOriginLacksIsRecordedAgain`.
  `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` is folded into the refused-board step as a last assertion over that step's run.
  The `prune`, `makeBoardOriginRefusePushes` and `landUnderAnotherCommit` helpers, the `boardRefusesPushes` field and the `deps` override for a refusing board return with them.
  The study's outcome line (`docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:10`) now says the flow runs over the four-pair template and the pairs its steps add.
  Red-checked, each through `lym gate test --tier 1 ./internal/loomcli -- -run TestParentPush_FlowOverOneHub`, each break then restored:
  - The owed hand-over retry in `payOwedSteps` made to drop the failure: `AFailedHandOverIsRecordedAndMadeAgain` failed at line 602, with no held-back record.
  - The done-write failure in `settleOnOrigin` ignored: `AFailedDoneWriteHoldsBackNoPushOfALaterLanding` failed at line 565 and `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` at line 632.
  - `hasParentWork` made to ignore unrecorded landing commits: `ALandingNoEntryRecordsIsRefusedAtFinalizeAndRecordedAgainPastIt` failed at line 490.
  - `RecordLanding`'s settled check skipped: the pruned and settled step failed at line 540.
  - `landingSettled` made to call a done run settled without asking origin: `ALandingOfADoneRunOriginLacksIsRecordedAgain` failed at line 658.
  - `BoardDoneWrite` made to wrap a refused push as a missing entry: the refused-board step's done-write assertion failed at line 643.
- **F2**: `_lym/landing/summary.md`.
  The What-changes list of kept scenarios now holds the restored ones.
  The Design-decisions list names every scenario still dropped: the removed landing commit, the dropped landing under a newer one, the removed pair, the beam parent held whole, the beam parent's dropped landing, the older tip past a run owned elsewhere, the dropped run owned elsewhere and the `SettleRefused` origin-only hand-over.
  It says `TestDecideParentPush` pins four of them and the rest have no test.
  The `TestRun` claim is gone, and the Measurements section says its after figures predate the restored steps.
  `lym loom validate-description` passes.
- **F4** (commits 327c4e562 and 429bb9bde), fixed differently.
  In `waitForFixtureProcessesToExit`, a pusher killed at or past the deadline renews the deadline, and the doc comment says so.
  No test was added or changed for it.
  The fixture-cleanup test passes under the change.
- **F5**: the single-seam bullet of `_lym/landing/summary.md`, fixed differently (see the frontmatter).
- **F6** (commit bc6f618d4): the `APusherAtOnce` row's patience is now `fixtureProcessPatience`, and the summary's line about the row says 10 s.
  Red-checked by removing the at-once kill: the row failed at line 67, after 10.03 s against the 10 s patience, and the kill was then restored.

The green gate after every restore: `lym gate test --tier 1 ./internal/loomcli -- -run 'TestParentPush_FlowOverOneHub|TestWaitForFixtureProcessesToExit'` ran 17 tests, and all 17 passed.

## Self-check

- fix-code-consistency, LOW: the study's outcome line still said "four pairs". Fixed as proposed in 5f14396b7.
- fix-code-correctness, LOW: the folded done-write assertion was not red-checked. Fixed: red-checked by breaking `BoardDoneWrite`, and it failed at line 643.
- fix-proposal, MEDIUM: the F5 text claimed the study's six are the six folded. Fixed: the bullet now says the study names none.
- fix-proposal, MEDIUM: the F2 text credited `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` with a run owned elsewhere. Fixed: the clause is dropped.
- fix-proposal, LOW: renewing the deadline on every pusher kill could hold the cleanup open. Fixed differently: the deadline is renewed only past the deadline (429bb9bde).

## Disputed

None.

## Deferred

None.

## Rulings

None.
