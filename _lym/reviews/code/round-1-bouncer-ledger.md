---
round: 1
ledger:
  - key: tented-friction-reflection-cannot-file
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: unguarded-github-writers-in-tent
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: overview-lines-outside-entry-scope
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: summary-overclaims-refused-verbs
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: intake-close-tent-refusal-before-listing-check
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tented-landing-gates-before-halt
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: board-skill-omits-tented-intake
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with eight findings: four MEDIUM and four LOW, none BLOCKING.
The loop converged on it, since both `design` findings are LOW.

The main theme is the reach of the tented refusals.
PR-Review, the `lym beam pr` verbs and pair teardown still attempt GitHub writes, while the page and the change description say none are made.
The friction reflection stencil has no way forward when `lym selfreport create` refuses.
The choice of rewording the claims or building more guards is open, and the latter needs the parent's ruling or a new board note.
