---
round: 1
ledger:
  - key: name-repair-process-count
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: set-hook-unused-claim
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: capture-and-wait-mark-derivation
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: psmux-notification-list-incomplete
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: psmux-shared-server-mode-unmentioned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: measure-window-departure-trailer
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: study-folder-layout
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found factual errors in the study's account of what lym and psmux do, one departure from the 60 s window without a trailer, and a study layout that differs from the research index's convention.
The two gating findings are the name repair's process count, which also feeds the replayed schedule and the measured figures, and the `set-hook` claim, which the change description repeats.
