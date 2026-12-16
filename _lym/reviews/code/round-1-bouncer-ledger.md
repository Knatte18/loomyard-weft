---
round: 1
ledger:
  - key: no-test-restarts-tenting-hub-orch
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: broker-spec-lacks-outsidetenter-refused-field
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: run-record-lookup-error-swallowed-on-revival
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shuttleengine-doc-revival-paragraph-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-and-orchengine-doc-watcher-switch-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings (F1 to F5), none gating. F1 (scope, MEDIUM) asks for a test that restarts a tenting hub with the orch outside tenter. F2 and F3 (design, LOW) cover the broker's missing refused field and a swallowed run-record lookup error. F4 and F5 (consistency, LOW) cover stale docs. The verdict is CONVERGED.
