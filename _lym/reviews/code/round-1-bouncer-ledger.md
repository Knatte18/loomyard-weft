---
round: 1
ledger:
  - key: host-baseline-test-row-not-discriminating
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: repeated-wording-ties-rerun-to-first-host
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: both-runs-claim-in-rule-text-and-doc
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: finding-line-omits-cpu-slack
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: summary-understates-issue-overshoots
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-omits-gateslot
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found six items, none gating: a test row that passes on either host's baseline (MEDIUM), then wording about the re-run, the CPU slack and the change description (LOW). Each carries a local fix stated in the review.
