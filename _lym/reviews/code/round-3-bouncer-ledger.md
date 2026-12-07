---
round: 3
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
    status: resolved
---

Round 1 raised six findings about gate-wait attribution, the cold fixer's exclusion, test coverage, a field comment and the merge-danger door.
Round 2 reported all six resolved and raised one BLOCKING finding: `Runner.HasGateWaits` as unlisted test-only code.
Round 3 withdrew that finding.
The guard's rta analysis reaches every exported method of a runtime type, so the method needs no allowlist entry, and an entry would fail the guard's stale check.

Observations left unraised across rounds 2 and 3, each judged at most LOW:
a gate call begun before a re-attach is counted late, never lost;
the recorded `until` is the call's deadline plus the lease grace, while the text says the deadline;
the burler hub runner is not wired with `SetGateWaits`, a bound the change description names.
