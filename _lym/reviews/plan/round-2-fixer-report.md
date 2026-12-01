---
dispositions:
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- **F18** (`_lym/plan/11-remeasure-doc.md`): the measuring command is now `lym gate test --wait --tier 1 --all --no-carry`.
  A new line says every run on both sides uses the flag, including the run that writes the git trace2 files.
  It gives the reason: the green record carries a passing tier over an unchanged tree, manual calls included (`internal/gatecli/doc.go:412-424`).
  The flag exists at `internal/gatecli/cli.go:142`.
- **F19** (`_lym/plan/04-anchor-change-flow.md`), checked against `internal/fabricengine/anchorchange_integration_test.go`:
  - The held move lock of a live change keeps asserting `in progress in process <pid>` (test line 392). The held move lock of a dead process keeps asserting `is starting in another process` (line 402). These words tell apart the two arms of `heldMoveRefusal` (`internal/fabricengine/anchorchange.go:159-165`, `internal/fabricengine/moverecord.go:72,91`). The sentence that dropped held-lock wording is gone.
  - The reserved-segment row keeps asserting `reserves` (line 325). The killed-record row still drops its wording, so it now has a sentence of its own. The no-record held-lock row stays as it was.
  - The empty own marker row stays and keeps asserting `is empty` (line 353), and the sentence that dropped it is gone. Its reason is the call at `internal/fabricengine/anchorchange.go:102`.
  - The restore-failure re-run keeps asserting `by hand` (line 617; the refusal is at `internal/fabricengine/anchorchange.go:287`).
  - The ImpactSummary now matches.
- No tests were added or changed: the target is a plan, so the red-check rule does not apply this round.
  The review notes that each kept row's failure once its branch is removed is unverified. Neither the review nor this round ran it, because a plan round has no implementation to break.

## Self-check

- fix-consistency: no findings.
- fix-claims, LOW: card 4's ImpactSummary described the kept held-lock wording as telling one refusal from a later one, but it tells apart the two arms of the held-lock refusal. Disposition: fixed as proposed. The ImpactSummary now names both purposes.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
