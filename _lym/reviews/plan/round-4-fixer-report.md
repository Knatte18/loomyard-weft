---
dispositions:
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
---

# Plan review round 4: fixer report

## Changes

- F18 to F22: ran `lym loom remove-card` for cards 29, 28, 27, 26 and 25, in that order.
  Each call removed the card file and its Card Index line, and moved or rewrote nothing.
  The plan holds cards 1 to 24, and `lym loom validate-plan` passes.
  A search of `_lym` outside the reviews found no mention of the removed cards in the overview outside its Card Index, or in cards 1 to 24.
- No test was added or changed, so there was nothing to red-check.

## Self-check

No fork reported a finding.

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
