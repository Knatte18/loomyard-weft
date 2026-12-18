---
round: 1
ledger:
  - key: lymbin-compile-comment-misstates-host-cost-cause
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: landing-summary-claims-starts-went-uncounted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW consistency findings, both about how the difference in cost between hosts is explained.
The `compile` doc comment (F1) and the change description (F2) each suggest a stamping build happens on both hosts.
According to the review, a host whose module root is not in a git checkout stamps nothing and starts no git.
The review gives the replacement text for both.
