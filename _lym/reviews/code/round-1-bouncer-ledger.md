---
round: 1
ledger:
  - key: per-test-claim-contradicted-by-two-rows
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: outlier-run-trim-hold-unstated
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: method-omits-worktree-sign
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gap-rounded-from-rounded-means
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the study `docs/research/farm-build-store-timing.md` and the tier0 trim test.
The code reading and the figures matched the run records, apart from four text findings.
F1 (the per-test claim two rows contradict) and F2 (the trim hold behind the outlier run) are MEDIUM; F3 and F4 are minor.
F2 is `design` class and gates.
Each fix names its exact text change, so all four are mechanical.
