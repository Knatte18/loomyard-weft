---
dispositions:
  - id: F11
    disposition: fixed-differently
    reason: "The value-per-arm split is made as proposed. A row checking only the decided value would miss the Terminal rule, so the verdict also gets a terminal method that redFirstFailure sets Terminal from and each row asserts; redFirstRunFactsOf is added so verify and redFirstFailure share one copy of the facts."
  - id: F12
    disposition: fixed
---

# Fixer report, plan round 2

## Changes

- F11, card 28 (`_lym/plan/28-loomshed-redfirst-rules.md`):
  - `internal/loomshed#redFirstFailure` joins the Edit list; `redFirstRunFactsOf` and `redFirstRunVerdict.terminal` join the Create list.
  - `decideRedFirstRun` splits the failed verdict into timed out, unjudged, green exit, hold and other exit, in the order of `redFirstFailure`'s switch.
  - `redFirstFailure` sets `Terminal` from `terminal` and switches on the value for the findings text; `arrival` holds on the hold value.
  - Each `TestDecideRedFirstRun` row asserts the value and its `terminal`.
  - The reviewer's unverified point, that the rows fail once the switch is broken: read in `internal/loomshed/redfirstgate.go`, `redFirstFailure` sets `terminal` per arm, apart from any decided value. The terminal rule therefore moves into `terminal`, which the rows assert.
- F11, card 30 (`_lym/plan/30-loomshed-gate-flows.md`): the code-beside-prose case asserts that the hold's line to the writer names the title `No test seam`.
- F12, card 36 (`_lym/plan/36-shedadapters-producer-rules.md`):
  - `decideHalf`'s arms are listed in reading order, with the fork-count mismatch before done.
  - `TestDecideHalf` has first-attempt, later-attempt and resume-probe mismatch rows, each with the ending done.
- `lym loom validate-plan` reports ok with no blocking finding after the last edit.
- No test was added or changed in the repository, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM, card 28 rows built a `verifytree.Result` against the overview's "staged rule functions" decision: fixed. The rows assert the value and its `terminal`.
- fix-consistency, LOW, card 36 required no first-attempt mismatch row: fixed.
- fix-claims, MEDIUM, same as the first fix-consistency finding: fixed.
- fix-claims, LOW, same as the second fix-consistency finding: fixed.
- fix-proposal, LOW, same as the second fix-consistency finding: fixed.
- fix-affected-set, LOW, the hold's way forward lost its assertion: fixed differently. The assertion is in card 30's real-git case, since a card 28 row builds only the package's fact struct.

The fix-affected-set report also notes, outside its set and this round's change, that the labels-read-error and record-read-error rows of `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` are in neither card 28's tables nor card 30's cases. Nothing was changed for it.

## Disputed

## Deferred with reason

## Handed to the parent

## Rulings
