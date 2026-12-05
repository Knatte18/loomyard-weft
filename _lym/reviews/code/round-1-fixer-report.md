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
---

## Changes

- F1 (commit d85cbd089): `contracts/stencils/loom/loom-template-arbiter.md` `## When you hand on` gains the sentence making a tackler's hand-back the exception, as proposed.
- F2 (commit 469724730): `TestGoDriver_Settle` gains the row "at full a seam that does not take hand-backs keeps a tackler's own hand-back with the parent and makes no arbiter call".
  Red-checked: with the `!d.deps.Arbiter.TakesHandBack` read removed from `arbiterTakesHandBack` (`internal/sheddriver/arbitrate.go`), the row failed through `lym gate test` (`drive_test.go:1292` saw an extra `arbiter:` call, `drive_test.go:1377` saw 3 stop reports, want 2).
  The break was restored and `git diff` was empty.
- F3 and F4: `_lym/landing/summary.md` edited as proposed (`**Blast radius:** shed`, "moves, with this change's edits, into").
  `lym loom validate-description` returned ok.
  Not committed, since the file lies under `_lym`.
- Self-check follow-up: the summary's `## Tests` bullet now also names the new row.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the summary's test list omits the new row. Fixed (summary edited as above).
- fix-consistency, LOW: `contracts/orchrole/orch-role.md:175` restates the hand-on rule for the orch. Disputed, premise false: that line governs what the orch sends to the operator, not the arbiter's call, and does not contradict the stencil.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- fix-consistency LOW on `contracts/orchrole/orch-role.md:175` — ground `premise false`: the line says what goes from the orch to the operator ("Only a design question goes to the operator"); the arbiter's exception for a tackler's hand-back does not change that rule.

## Deferred

None.

## Rulings

None.
