---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The review's fix says to fail one's done write by F1's chosen route, which is undecided. The subtest fails it through the board module's own refusal instead: failDoneWriteOf gives the entry a dependency the board does not hold, so the real SetStatusPushed refuses. It asserts origin's tip unchanged, one's landing standing, one not done and no failed-push record."
  - id: F4
    disposition: fixed-differently
    reason: "The review proposed chmod on board.json or an unreachable board origin, both unverified. The subtest provokes the board's own dangling-dependency refusal through board.json state, calls the real DoneWrite seam, and asserts an error that is not ErrTaskNotFound while the run is not done."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F1 is a `decision`-class finding and went to the parent; it is not in this report.

## Changes

- F2, F3, F4, F5 (`internal/loomcli/parentpush_integration_test.go`, commits `loomcli: fix F2, F3, F4, F5` and `loomcli: fix F5 — drop the padding field`):
  - `AFailedDoneWriteHoldsBackNoPushOfALaterLanding` also asserts the landing entry's `IntervalS` is 120, the base minute doubled, which only an owed pass result writes (F2).
  - New helper `failDoneWriteOf` edits one entry of `board.json` to depend on a missing entry, so the real board module refuses that run's status writes alone.
  - New subtest `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` (F3): origin's branch is ahead of an unsettled on-origin landing; the pass pushes nothing, records no refusal, and leaves one's landing standing.
  - New subtest `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` (F4).
  - The `settledAgain` table gained row `ALandingOfADoneRunOriginLacksIsRecorded` (done entry, tip not on origin, no prior recorded landing) and a `wantLandings` column (F5). The optional unreadable-board row was not added.
- F6 (`internal/runpusher/parent.go`, commit `runpusher: fix F6`): `SettleRefused` returns `clearRecordedGap`'s result alone when no refusal stands, and `owed(unsettled)` only after recording a standing refusal. The doc line says so.

- Gate repair: the doc comment of `failDoneWriteOf` was wrapped mid-sentence; it now holds one sentence per line (commit `loomcli: fix F2 — break the failDoneWriteOf comment at its sentence`).

## Red-check

Each test was run with its code broken, through `lym gate test --tier 1 ./internal/loomcli -- -run TestParentPush`, and failed:

- `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`: with `settleParent` returning nil for an unsettled landing, interval = 60s, want 120s.
- `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`: with the on-origin skip in `pushParent` disabled, the subtest failed (landings = []).
- `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError`: with `DoneWrite` swallowing every error, it returned nil and the subtest failed.
- `ALandingOfADoneRunOriginLacksIsRecorded`: with `landingSettled` ignoring origin, landings = [], want 1.
- F6 is not red-checked: no test covers the `SettleRefused` return, and the finding is not a coverage gap.

Every break was restored; `git diff` showed only the intended change before the commit.

## Self-check

- fix-code-correctness, LOW: no test pins the new `SettleRefused` return. Disputed? No: not fixed further, since the review's finding is not a coverage gap and F6 is listed as not red-checked above.
- fix-code-correctness, LOW: the two `failDoneWriteOf` tests do not assert why the write failed. Not fixed further: the red-checks show the error is real and is not `ErrTaskNotFound`, and the cause is the helper's only edit.
- fix-proposal, LOW: F6 drops the owed return when no refusal stands. Not fixed further: it is the review's change, and the next pusher tick retries the landing.
- fix-proposal, LOW: the 120 literal assumes the zero timing default. Not fixed further: the review named that value.
- fix-proposal, MEDIUM: the F3 red-check failed on `landings = []`, so what it pins is unclear. Not fixed further: the subtest passes with the skip and fails without it, and `requireRefusal` follows the bundled assertion.
- fix-proposal, LOW: F4's provocation edits `board.json` without the lock. Not fixed further: a later `Load` refusal would be a different cause, and the test would then need a new route.
- fix-proposal, LOW: the `wantExplained` field was padding. Fixed: removed in the last commit.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None. F1 went to the parent.

## Rulings

None reached this round.
