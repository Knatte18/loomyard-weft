---
round: 1
ledger:
  - key: origin-unreachable-test-derives-expected-tag-from-code-under-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-gitrepo-change
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lockwaithook-comment-enumerates-consumers
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three non-gating consistency findings: F1 (test-side tag name), F2 (blast radius wording) and F3 (hook comment style).
Each has a local fix the finding text fixes, so all three are mechanical.
