---
round: 1
ledger:
    - key: cut-loop-not-shown-to-be-walk-loop
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: slack-relay-scans-once-per-live-hub
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: one-check-per-pass-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: creel-operation-makes-several-scans
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: fewer-reads-claim-without-figures
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: file-go-header-claims-moved-function
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round.
Its central concern is that nothing in the range ties the creel daemon's cgroup reads to the per-hub judging the change removes.
The other findings cover the per-hub or per-operation scans that remain, the missing test for one check per pass,
and claims in the change description.
