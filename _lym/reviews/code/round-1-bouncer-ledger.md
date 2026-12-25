---
round: 1
ledger:
    - key: run-a-cost-reported-lost-but-on-record
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: smaller-go-comparison-runs-on-record
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: fault-2-cites-printing-line-not-deciding-code
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-d-fixer-gate-call-labelled-carried
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: landing-time-precedes-landing-gate
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: fault-1-heading-claims-too-much
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 reviewed the trial report `docs/research/csharp-run-trial.md`.
The review says the row times, the costs of runs B to E, the landed line counts, the gate-call data and the Go cost figures agree with the records.
Open are two false statements about what the records hold (run A's cost, comparable Go runs), a wrong code reference in fault 2, and three LOW inconsistencies in wording and times.
