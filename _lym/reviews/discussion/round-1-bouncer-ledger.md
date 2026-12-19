---
round: 1
ledger:
    - key: farm-fallback-rows-not-tier0-able
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: before-after-figures-base-across-parent-merge
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: missing-farmcore-case-untested-while-note-waits
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: farm-pair-refusal-tries-root-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: peer-link-own-user-merge-and-skip-scope
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: fold-card-trips-test-count-gate
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hand-check-misses-unlisted-deletions
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: fallback-cases-second-reader-live-lease-flow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unmarked-attempt-test-into-marked-flow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: order-against-farm-keep-runs-on-septim
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, with no prior ledger.

The open design points are: which farm decisions can move to tier0 tables when the scripted rows assert effect order (D2, D4); what the before and after figures are compared against when a parent merge brings new tests (D7); how a rule stays tested while a missing `farmcore` row waits on a note (D2, D5); and whether the peer-link and own-user tests merge, given that the own-user test skips whole on some hosts (D4).

The rest are local corrections to D4, D5 and D6.

The order against `farm-keep-runs-on-septim` is for the run's parent.
