---
round: 1
ledger:
  - key: stencils-sandbox-grant-lacks-creel-exception
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: docs-and-warnings-sandbox-grant-lacks-creel-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two findings, both about statements of the sandbox grant that lack the new `creel` exception.
The first key covers the agent-facing stencils (review F1).
The second covers package docs, the creel template comment, the board's steps warning and the board skill (review F2).
No design-class or BLOCKING finding was raised, and the loop converged this round.
