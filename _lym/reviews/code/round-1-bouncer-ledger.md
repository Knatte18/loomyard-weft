---
round: 1
ledger:
    - key: timed-host-rule-not-a-deployed-spec
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: timed-host-job-missing-phrase-row
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: host-local-fallback-misread
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: host-farm-spans-machines-and-throttle
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: way-forward-host-local-ignores-timed-calls
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
---
Round 1 (F1 to F5, in ledger order).
The timed-host rule sits in a stencil fragment while the orch role restates it without the fallback, though the one-job-text pattern asks for a deployed spec with a read verb.
The merged job has no `jobPhraseRows` row.
The rule's text misreads a `host local` summary line and leaves a `--host farm` call with no farm unhandled, and it does not require the compared lines to name the same farm machine and throttle state.
Go-composed way-forward messages still name `--host local` with no word on timed comparisons.
