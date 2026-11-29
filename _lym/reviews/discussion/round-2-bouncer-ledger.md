---
round: 2
ledger:
  - key: drift-recapture-refused-by-precondition
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: parked-state-order-act-and-resume
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: park-mark-and-record-survive-goto
    rounds: [1]
    status: resolved
  - key: dependency-await-reentry-repeats-steps
    rounds: [1]
    status: resolved
  - key: over-cap-stuck-no-way-forward
    rounds: [1]
    status: resolved
  - key: snapshot-yield-premise-and-bound
    rounds: [1]
    status: resolved
  - key: park-mark-commit-repeat-and-order
    rounds: [1]
    status: resolved
  - key: amendment-route-edge-and-bound
    rounds: [1]
    status: resolved
  - key: go-recorded-entry-by-label
    rounds: [1]
    status: resolved
  - key: cardless-entry-and-gate-coverage-unchecked
    rounds: [1]
    status: resolved
  - key: readrun-park-mark-without-pair
    rounds: [1]
    status: resolved
  - key: ahead-of-lost-in-board-writes
    rounds: [1]
    status: resolved
  - key: wait-path-aligned-tip-unset
    rounds: [1]
    status: resolved
  - key: dependency-await-merge-reuse-ambiguous
    rounds: [1]
    status: resolved
  - key: plan-ahead-record-yaml-unknown-keys
    rounds: [1]
    status: resolved
  - key: new-stuck-list-and-criteria
    rounds: [1]
    status: resolved
  - key: acceptance-criteria-gaps
    rounds: [1]
    status: resolved
  - key: new-settings-defaults-missing
    rounds: [1]
    status: resolved
  - key: parked-term-collides-with-parked-driver
    rounds: [1]
    status: resolved
  - key: wait-ignores-later-added-dependency
    rounds: [1]
    status: resolved
  - key: not-for-now-bound-unsettled
    rounds: [1]
    status: resolved
  - key: resume-step-wrong-for-ahead-await
    rounds: [1]
    status: resolved
  - key: stale-snapshot-inputs-after-wait-merge
    rounds: [1]
    status: resolved
  - key: dobby-view-waiting-list-sentence
    rounds: [1]
    status: resolved
  - key: parked-run-count-unbounded
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: owned-elsewhere-exemption-source
    rounds: [1]
    status: resolved
---

Round 2 closed most of round 1's keys.
Three stay open, each narrowed to a gap its round-1 fix left.

- `parked-state-order-act-and-resume`: the state's order and act answer are now stated,
  but no channel carries the `Parked` aside to the child process that judges the dobby's resume pass.
- `drift-recapture-refused-by-precondition`: the re-capture is now admitted,
  but the fast-forward premise is unpinned and fails on a local-parent fork point, and the detached capture child is unhandled on re-entry.
- `parked-run-count-unbounded`: the bound reads `ahead_of`, which is written after the start, so one start pass can overshoot.

`not-for-now-bound-unsettled` is settled by added entries; the writer's matching record and support-log edits were reported as still owed.

The review lists further items below its incremental bar, none of them findings.
