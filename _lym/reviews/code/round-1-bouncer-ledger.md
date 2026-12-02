---
round: 1
ledger:
  - key: kind-change-skips-open-member-refusal
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: list-members-brief-swallows-stat-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: root-listing-omits-orphaned-members
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: doc-and-summary-misstate-merge-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-skill-lacks-project-verbs
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: duplicate-list-project-refusal-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, all open.
The one gating finding is the kind-change gap in the project-removal rule; the other five are LOW.
Each fix text names the edit, so all are classed mechanical.
