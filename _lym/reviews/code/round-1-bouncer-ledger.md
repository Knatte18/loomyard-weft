---
round: 1
ledger:
  - key: loosened-checks-name-no-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: unrun-file-length-test-not-named
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: removed-list-denies-kept-cover
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: trailer-reasons-misstate-removed-tests
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stand-in-row-names-emptied-wait-file
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: session-ends-recording-without-a-user
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings and no `design` finding.

- The loosened-check trailers give a judgement and no measured cause; the stated fix leaves the removals and defers the question to the run's parent.
- The change description omits the unrun file-length test in `cmd/lym`, overstates what is left uncovered, and is where the corrected reasons for two trailers belong.
- A stand-in row in the loom-landing research doc still names a test file the diff emptied.
- The `session-ends` recording has no user left; the stated fix leaves it and defers removal to the run's parent.
