---
round: 2
ledger:
  - key: gate-wait-keyed-to-run-starter
    rounds: [1]
    status: resolved
  - key: gate-fixer-waits-not-excluded
    rounds: [1]
    status: resolved
  - key: front-strand-write-untested
    rounds: [1]
    status: resolved
  - key: merge-danger-door-two-way
    rounds: [1]
    status: resolved
  - key: gatewaits-field-uncommented
    rounds: [1]
    status: resolved
  - key: gate-wait-wiring-untested
    rounds: [1]
    status: resolved
  - key: has-gate-waits-test-only-unlisted
    rounds: [2]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
---

Round 1 raised six findings about gate-wait attribution, the cold fixer's exclusion, test coverage, a field comment and the merge-danger door.
Round 2 reports all of them resolved.
It raises one new BLOCKING finding: `Runner.HasGateWaits`, added for the wiring tests, is test-only code with no allowlist entry.
The reviewer could not run the guard, so that the method is unreached is unverified.

Round 2 also recorded observations it did not raise as findings.
They concern a still-waiting call that began before a re-attached run's window, the deadline-versus-grace wording, and a call that ends inside `startOrJoin`.
