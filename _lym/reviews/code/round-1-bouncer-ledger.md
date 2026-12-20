---
round: 1
ledger:
  - key: failed-capture-refusal-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: check-findings-output-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1: the test cut dropped two CLI wiring checks that the engine rows do not cover.

- `failed-capture-refusal-untested` (F1): `capture_integration_test.go` discards the envelope of `lym drift capture`, so the verb's refusal of an already-failed capture is untested.
- `check-findings-output-untested` (F2): `check_integration_test.go` no longer asserts that `lym drift check` prints `findings`.

Both fixes are spelled out in the review; neither has been verified to fail against broken code.
