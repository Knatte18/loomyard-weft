---
round: 1
ledger:
  - key: gate-site-list-omits-jacquard-sites
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: scopecall-green-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings, neither gating.
F1 asks the change description to list Webster's end and round gates and Harden-Burler-Fix's no-carry call.
F2 asks for a corrected comment on `scopeCall.green`.
