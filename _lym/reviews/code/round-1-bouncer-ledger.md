---
round: 1
ledger:
  - key: crashreport-test-runs-in-task-gates
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tier5-contradicts-tier-rule-text
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: watch-paths-narrowing-rule-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: no-carry-untouched-tier-says-runs-none
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: deploy-docs-say-release-always-signed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: deploy-way-forward-wrong-without-release-key
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: proposed-tier5-config-drops-env
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: watch-paths-warning-says-ranked
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened eight keys, from findings F1 to F8 in that order.
The only gating one is `watch-paths-narrowing-rule-untested`: the rule for which calls narrow a `watch_paths` tier sits in the CLI shell with no test, and the proposed fix moves it into `gatecore` and changes `WatchPathsFacts`.
`crashreport-test-runs-in-task-gates` leaves the author a choice between accepting the .NET test in task gates and keeping it out by marker.
