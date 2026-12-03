---
dispositions:
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The verdict is real as proposed, but the proposed replacement text speaks of a recorded GitHub stand-in that a later test adds. One exists already, internal/testkit/ghrec (ghrec.go:1), so the row names it and says its scenarios drive a pull request client today."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed text kept an otherwise-unchanged claim that the reorder in internal/beamcli/dobbyintake.go disproves: a record dropped during the GitHub read now counts too (RemoveTask, internal/boardengine/board.go:348), and when both reads fail the GitHub error is returned. The description states both."
---

# Fixer report, code round 1

## Changes

- F3: `internal/beamcli/dobbyintake_integration_test.go`, the comment above `ignored` claims only the creation time is checked, and says the handle goes unchecked (commit a8633f772).
- F4: `docs/research/no-fake-other-modules/mail-board.md`, the `intakeHarness` `List` row reads `real`, and its replacement names the `List` wiring, the board filter and `hubissues` over answers recorded in `ghrec` (commits 4ea7791a5 and a173cfaab).
- F5: `_lym/landing/summary.md`, the `dobbyintake.go` bullet states what the reorder changes. `lym loom validate-description` passes.

No test was added and no assertion changed, so nothing needed a red check.
`TestHubIntakeDeps_ReadsTheBoard` passed at tier1 after the F3 edit.

## Self-check

- fix-code-correctness, LOW (the otherwise-unchanged claim in the description misses a dropped record and the error precedence): fixed with an own wording.
- fix-consistency: no findings.
- fix-proposal, MEDIUM (the F4 row's text implies no recorded GitHub stand-in exists): fixed with an own wording that also says what `ghrec` drives today.
- fix-proposal, MEDIUM (the same description claim): merged with the fix-code-correctness finding, fixed.
- fix-affected-set: no findings.

The fix-proposal report also notes, outside its lens, that `internal/testkit/ghrec` bears on the F1 `fix` text's statement that no GitHub stand-in kit exists.

## Disputed

None.

## Deferred

None.

## Rulings

None.
