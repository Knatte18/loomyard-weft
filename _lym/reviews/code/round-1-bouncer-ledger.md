---
round: 1
ledger:
  - key: auth-step-refusal-clear-unchecked
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-top-level-test-count-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings and nothing gating.

- `auth-step-refusal-clear-unchecked` (F1): in the folded conditions test, a failed-push record left after the Auth step would let the records-branch step pass on it. The finding's fix moves the Auth row earlier in the steps table; the reviewer did not verify by a run that the flow then fails on a no-op clear.
- `summary-top-level-test-count-wrong` (F2): the Measure table in `_lym/landing/summary.md` says 22 top-level tests; the review counts 24, matching the ranking doc.
