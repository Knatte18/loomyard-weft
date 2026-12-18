---
round: 1
ledger:
  - key: link-opens-on-claimed-name-and-key
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: production-peer-service-test-flags-bind-loopback
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: failed-status-read-keeps-old-admission
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: absent-userid-fails-open
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: debian-package-patterns-disagree
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: one-invalid-package-stops-every-offer
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: handed-out-key-marked-after-unmark
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1, first ledger. Seven findings are open.

F1 and F2 are MEDIUM decisions that need the parent's ruling. F2 cites the declared PATTERN-peer-join text, so it gates the loop.

F3 is a LOW decision.

F4, F6 and F7 are LOW design findings, and F5 is a LOW consistency finding. Each has a fix its text already names.
