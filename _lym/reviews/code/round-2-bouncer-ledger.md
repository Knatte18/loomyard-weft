---
round: 2
ledger:
  - key: link-opens-on-claimed-name-and-key
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: production-peer-service-test-flags-bind-loopback
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-status-read-keeps-old-admission
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: absent-userid-fails-open
    rounds: [1]
    status: resolved
  - key: debian-package-patterns-disagree
    rounds: [1]
    status: resolved
  - key: one-invalid-package-stops-every-offer
    rounds: [1]
    status: resolved
  - key: handed-out-key-marked-after-unmark
    rounds: [1]
    status: resolved
---

Round 1's four LOW mechanical findings (F4 to F7) are resolved in round 2.

Three keys stay open. The arbiter's rulings on the link claim (F1, now F8) and the loopback test flags (F2, now F9) are not yet written into doc.go and PATTERN-peer-join.md; both are MEDIUM and gate. The failed-status-read gap (F3, now F10) is a LOW decision held by the parent.
