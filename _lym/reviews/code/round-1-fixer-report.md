---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `abec247dd`): in `BurlerFixProducer.Call` (`internal/shedadapters/burlerfix.go`), the `if unrecorded != nil {` branch now clears `GateRetired` in the round's snapshot record before `archiveRound()`.
  A failed write is logged with a Warn in the style of `markGateRetired`'s, and the refusal still returns.
  The clear in the `DecisionsRouted` write is unchanged.
  As the review states, no test row was added.
- Gate: `lym gate test --guards ./internal/shedadapters` passed in tier0 and tier1 (tier0 1143 passed, 1 skipped; guard tier0 504 passed; guard tier1 53 passed), with vet clean.
- `lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
