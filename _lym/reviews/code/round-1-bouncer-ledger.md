---
round: 1
ledger:
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stallresentat-comment-omits-switch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: switchaccountatlimit-doc-held-turn-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: apierrorretrybackoff-doc-omits-role
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 was the first round and had no prior ledger.
The review approved the change and raised four consistency findings, none gating.
F1 is a missing Root-Cause trailer, F2 and F4 are incomplete comments in `apierrorretry.go`, and F3 is a stale doc comment in `accountrelaunch.go`.
Each fix is local and its text is given in the finding.
