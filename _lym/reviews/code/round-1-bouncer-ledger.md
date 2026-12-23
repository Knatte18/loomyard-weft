---
round: 1
ledger:
  - key: held-back-run-hides-expected-tests
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-check-after-figures-missing
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: farm-skips-reported-as-local
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: missed-test-passes-unrun
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merged-counts-wrong-on-repeated-runs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-change-claim-misses-budget-rerun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: status-shows-slot-wait-for-running-tier
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: typing-lag-not-named-unrun
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: local-work-lists-omit-expected-tests
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: skipped-rerun-end-unread
    rounds: [1]
    status: open
    class: scope
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so no key recurs.
The reviewer finds that the change does what the goal asks on every exit of a farm attempt, and ran no tests.

The one gating key is `held-back-run-hides-expected-tests`: the newest farm record of a package decides the whole package, including tests that record's `-skip` kept out of the run.
Its fix adds a record field and changes how the expected list is decided, so it needs a fresh review.

`farm-check-after-figures-missing` is a choice for the run's parent: accept the gap with the by-hand check, or take the after figures once this version is installed.

The rest are local corrections.
The reviewer rejected making the farm's budget re-run wait for the local run, since that wait would hold the farm lease, which the goal forbids.
