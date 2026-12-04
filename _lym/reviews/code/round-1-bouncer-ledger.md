---
round: 1
ledger:
  - key: leadsbatch-cleared-outcome-leaks-on-lock-free
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: finalize-doc-forbids-fixer-change-leader
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-landing-leader-line-such-a-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-omits-earlier-same-day-incident
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, none carried from an earlier round.
The gating one is the cleared `failed` outcome left off a fixer-change entry when the lead frees the lock on the session-needed and conflicted-leader paths.
The other three are a stale doc comment, a pattern line that points back at the wrong run, and a summary that leaves the earlier incident unexplained.
