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
    disposition: fixed
---

## Changes

- F1: replaced the Codex bullet in `_lym/landing/summary.md` with the proposed lines.
- F2: changed the blast radius in `_lym/landing/summary.md` to `shuttle`.
- F3: added the beat bound to the doc of `statusLineRefreshSeconds`, and after the self-check to the doc of `sampleSpacing`.
- F4: added the missing space in `internal/shuttleengine/doc.go`.
- F5: reworded the `sessionAt` field comment in `internal/battenshed/innerrun_halted_test.go`.

The code changes are comments only, so no test was added or changed.
`lym gate test --guards` passed over the changed packages, and `lym loom validate-description` passes.
The `_lym` edits of F1 and F2 are not committed by this round.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the F3 note sits on the derived constant, not on `sampleSpacing`): fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
