---
round: 1
ledger:
  - key: errored-landing-lock-test-never-takes-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: fixer-attempt-record-writes-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: stale-landing-failure-record-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: kept-landing-report-copies-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: paused-lock-wait-halt-untested-through-finalize
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: escalate-stop-prefix-untested-through-finalize
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: run-landed-during-preverify-untested
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: loosened-check-trailers-and-description-omit-removals
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: loosened-check-trailers-give-no-measured-cause
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: isancestor-fake-ignores-arguments
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: mergeshuttle-row-lists-non-users
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: two-kept-unlocked-tests-unaccounted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: rewritten-test-function-doc-comments
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round, so there is no prior ledger. The review found the production change (`runQueueUpkeep`) right and the line, test and git process figures matching.

The open items are about the test cut in `internal/landingshed`: one new test that does not reach what it names, several record and halt checks removed with nothing in their place, and trailers and a change description (`_lym/landing/summary.md`) that do not account for every removal. The review read and traced code only; no test or gate was run, and its proposed test changes are marked unverified.

`loosened-check-trailers-give-no-measured-cause` is proposed by the review for deferral to the run's parent, since the board entry asks for the removals by a rule about risks. Its `mechanical` mark reflects that the proposed handling changes no design.
