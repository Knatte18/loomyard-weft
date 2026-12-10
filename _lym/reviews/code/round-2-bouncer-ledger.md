---
round: 2
ledger:
    - key: rank9-ships-without-launch-check-rank3-unchecked
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: rank11-left-out-without-ruling
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: NIT
      fix: mechanical
    - key: brief-rubric-drops-review-range-and-rulings-rule
      rounds:
        - 1
      status: resolved
    - key: darn-table-board-read-wrong-way-forward
      rounds:
        - 1
      status: resolved
    - key: preflight-skips-conditional-darn-fragments
      rounds:
        - 1
      status: resolved
    - key: judge-directive-cut-reaches-every-bouncer-judge
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: NIT
      fix: mechanical
    - key: ask-test-tautological-head-equality
      rounds:
        - 1
      status: resolved
    - key: include-git-instructions-asserted-twice
      rounds:
        - 1
      status: resolved
    - key: handback-doc-keeps-verdict-file
      rounds:
        - 1
      status: resolved
    - key: hublocation-doc-omits-board-config
      rounds:
        - 1
      status: resolved
---
Round 1 opened ten keys.
Round 2 resolves seven: the brief rubric's review range and Rulings rule, the two darn Preflight error paths, the two test-economy notes and the two doc-comment wordings.

Rank 9 stays open and BLOCKING.
The record's ruling arbiter-r1-303c9b settled the design question by ordering `includeGitInstructions` reverted and rank 9 named beside rank 3 as waiting on a launch,
so what remains is a mechanical revert across `settings.go`, `doc.go`, the settings golden, the change description, the study report and the research index.
Round 2's fixes only dropped the duplicate test assertion.

Rank 11's omission and the judge directive's wider reach are each settled by a ruling (arbiter-r1-3e965b, arbiter-r1-19d61c) and carried at NIT for the parent to close, with no fixer work.
