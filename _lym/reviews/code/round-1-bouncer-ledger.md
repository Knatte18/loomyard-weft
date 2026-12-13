---
round: 1
ledger:
  - key: steps-warning-states-old-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: stencils-hubwide-refusal-lacks-sandbox-exception
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: tenter-policy-left-operator-side-unrecorded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: owner-run-routes-refusal-through-sandbox
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: target-hub-not-checked-against-machine-record
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: read-failure-refusals-two-way-forwards
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-module-map-misses-sandboxhub
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings, all new: no BLOCKING, three MEDIUM, four LOW.
The permit itself drew one design finding, at LOW: the written hub is identified by its shortname record alone.
The rest are texts not updated for the sandbox exception (run-steps warning and its docs, stencils, overview map), refusal message shape, and two choices for the parent (`_tenter/` policy staying operator-side, and an owner run widening its reach through a sandbox's own list).
The loop converged in this round.
