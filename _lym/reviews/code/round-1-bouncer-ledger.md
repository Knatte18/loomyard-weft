---
round: 1
ledger:
  - key: refusal-table-repeats-covered-rows
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: redeploy-comment-omits-swap-back
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW findings.
F1 asks to delete a refusal table whose rows other tests in the file hold.
F2 asks to correct a comment in the redeploy subtest so it names the possible swap back.
Neither gates, so the loop converged in round 1.
