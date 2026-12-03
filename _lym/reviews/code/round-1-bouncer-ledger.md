---
round: 1
ledger:
  - key: claim-comments-say-spawned-pusher-carries-commit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: spawnsync-comment-claims-every-failed-spawn-logged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deferral-log-line-names-held-lock-for-every-deferral
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stopclass-board-claim-doc-still-names-held-lock
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with no prior ledger.
It raised four LOW `consistency` findings (F1 to F4) about comment, log and doc wording in the claim-deferral change.
Each carries a local fix.
