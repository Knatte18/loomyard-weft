---
round: 1
ledger:
  - key: tenting-inside-a-tent-standins-unused
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: checkstart-stopped-param-single-value
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-summary-says-no-test-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none gating.

- `tenting-inside-a-tent-standins-unused` (F1): the stand-ins for a start made inside a tent lost their only user with the code run; code, docs, tests and one pattern background file still carry them.
- `checkstart-stopped-param-single-value` (F2): the `stopped` parameter has one value left.
- `landing-summary-says-no-test-run` (F3): `_lym/landing/summary.md` states no test was run, though recorded gates passed afterwards.
