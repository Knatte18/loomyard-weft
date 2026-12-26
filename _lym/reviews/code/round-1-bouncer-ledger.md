---
round: 1
ledger:
  - key: dropped-fixer-assertion-no-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: chain-base-expected-from-commit-under-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round. The review approved the diff and raised two non-gating findings, both in `internal/loomcli/finalize_queue_bisect_test.go`.

- `dropped-fixer-assertion-no-measured-cause` (F1): the removal is what the record's added entry asks for. The open item is a ruling from the run's parent that accepts the worded reason in place of a measured cause; the finding says to leave the removal in place.
- `chain-base-expected-from-commit-under-test` (F2): the finding gives the replacement line, taking the base from the parent's own head again. It states that the edit has not been run.
