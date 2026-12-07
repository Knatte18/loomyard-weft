---
round: 1
ledger:
    - key: chased-overrun-stall-dropped-while-at-work
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: background-busy-counts-as-mid-turn
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: at-work-takes-whole-of-waitlive
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: no-test-keeps-recorded-overrun-on-failed-read
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: dead-driver-skips-work-read
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: session-state-log-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: session-state-read-doc-and-warn-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-incomplete-waits-and-failed-reads
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: overrun-way-forward-names-agent-at-work
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round.
The open findings centre on how the row-overrun stall treats a run at work: whether a chased stall survives it,
which session states and waits count as work, and what happens when the work is not read.
The rest are a missing test for the failed-read keep and stale or incomplete text.
