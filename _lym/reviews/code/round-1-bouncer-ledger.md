---
round: 1
ledger:
    - key: probe-pass-covers-only-first-failing-tier
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: landing-background-states-old-bisection-rule
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: prefix-tree-not-gated-whole-after-probe-pass
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
---
Round 1: F1 is the probe-coverage gap (a probe built from the rerun can miss failures in later tiers). F2 is the stale PATTERN-landing bisection bullet, which F1's fix settles. F3 is the parent's call on accepting the ungated prefix tree.
