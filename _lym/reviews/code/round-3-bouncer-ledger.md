---
round: 3
ledger:
  - key: git-calls-halving-bar-not-met
    rounds: [1, 2, 3]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: research-study-preamble-and-index-not-updated
    rounds: [1]
    status: resolved
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: bolt-repo-advanced-mutation-unasserted
    rounds: [1]
    status: resolved
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: summary-measurement-and-cause-claims-wrong
    rounds: [1]
    status: resolved
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: reaching-status-push-empty-backoff-check-dropped
    rounds: [1]
    status: resolved
    class: consistency
    severity: LOW
    fix: mechanical
  - key: registered-hub-copied-after-replayers-installed
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: owner-fixture-copy-repeats-path-literals
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
---
Round 1 opened five findings and round 2 resolved four of them: the study preamble and index entry, the Bolt `repo_advanced` mutation assertion, the summary's measurement and cause claims, and the empty-backoff check of a reaching status push.

The git-calls bar stays open. `internal/boardengine`'s tier1 git calls fell from 5,382 to 4,090 (measured on 2346c0cec), about 24% where at least half was asked.
The parent ruled to accept 4,090 with no check dropped.
Round 3 lowered the finding to LOW: there is nothing to build, and it closes only when an Added after Discussion entry settles it.

Round 3 opened two BLOCKING findings, both in test files and both citing a PATTERN entry:

- `originreconcile_integration_test.go`: the run-scope subtest of `TestReconcileOrigin_EndedRuns` copies a registered hub after the test installs the Bolt replayers.
- `ownerset_integration_test.go`: `newOwnerFixture` rebuilds the copied fixture's paths from literals that its builder and `newBareRemote` also write.
