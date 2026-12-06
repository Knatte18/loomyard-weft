---
round: 1
ledger:
  - key: measure-call-stand-in-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: no-tier-row-asserts-stencil-prose
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 (`measure-call-stand-in-comment-stale`) is the `measureCallStandIn` doc comment still naming the old no-tier call.
F2 (`no-tier-row-asserts-stencil-prose`) is the new no-tier `TestDarnSpec` row pinning stencil prose beyond branch selection.
Both fixes are local text edits the review spells out.
