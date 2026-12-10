---
round: 1
ledger:
  - key: rank9-ships-without-launch-check-rank3-unchecked
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: rank11-left-out-without-ruling
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: brief-rubric-drops-review-range-and-rulings-rule
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: darn-table-board-read-wrong-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: preflight-skips-conditional-darn-fragments
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: judge-directive-cut-reaches-every-bouncer-judge
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: ask-test-tautological-head-equality
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: include-git-instructions-asserted-twice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: handback-doc-keeps-verdict-file
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: hublocation-doc-omits-board-config
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so the ledger opens with the review's ten findings, all open.

Two findings need the run's parent.
The first: rank 9 (`includeGitInstructions: false`) ships on documentation alone, while rank 3 (`permissions.deny` per agent type) is left out for the same missing launch.
The second: rank 11 is left out because its text lives in a hub heddle entry.
The judge directive's reach past the Code-Bouncer judge is a LOW decision for the parent too.

The one gating design finding is the brief Code-Review rubric, which lost the `review_base` range and the rule that a ruling-settled finding is not raised again; the review gives its fix text.
The remaining findings are local corrections: two darn Preflight error-path gaps, two test-economy notes and two doc-comment wordings.
