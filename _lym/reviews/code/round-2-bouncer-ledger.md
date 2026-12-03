---
round: 2
ledger:
  - key: own-origin-read-ambiguous-other-prefix
    rounds: [1]
    status: resolved
  - key: removal-probe-skips-remote-read
    rounds: [1]
    status: resolved
  - key: budget-exempt-row-not-reported
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: timings-method-and-pairteardown-slowdown
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: no-into-clone-narrow-test
    rounds: [1]
    status: resolved
---

Round 1 raised two gating design findings, on the own-origin read and the removal probe, two decision findings and two LOW consistency items.
Round 2 reports the design and consistency items resolved.
The two decision findings remain open for the run's parent:
the `package_budget_exempt` row for `internal/fabriccli` is not reported,
and the timings were not taken as the Goal names while `internal/pairteardown` got slower.
Round 2 raised no new key.
