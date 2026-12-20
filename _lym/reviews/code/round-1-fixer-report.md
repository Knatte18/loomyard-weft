---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commit `b53827921`, comments only, in `internal/shedcli/parity_test.go`:

- F1: the doc comment above `seedRunForTest` states only what the function does; the claim about which cases call it is gone.
- F2: "The order matters three times." is now "The order matters where a step leaves state a later step would see:".

`lym gate test --guards ./internal/shedcli` passed and `lym loom lint-comments` reported nothing to fix.
No test was added and no assertion changed, so no red check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
