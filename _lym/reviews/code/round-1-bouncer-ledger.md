---
round: 1
ledger:
  - key: refusal-undercounts-new-comments
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: vetted-count-includes-pointer-comments-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: help-lost-fold-slug-fact
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 raised three small findings, all with wording fixes the review text spells out.
The refusal message can undercount new comments when one was also deleted (F1). The skill doesn't say that the vetted count includes lym's own pointer comments (F2). The shortened help dropped what a fold's slug names (F3).
None is gating.
