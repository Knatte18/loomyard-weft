---
round: 1
ledger:
  - key: drift-recapture-refused-by-precondition
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: parked-state-order-act-and-resume
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: park-mark-and-record-survive-goto
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: dependency-await-reentry-repeats-steps
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: over-cap-stuck-no-way-forward
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: snapshot-yield-premise-and-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: park-mark-commit-repeat-and-order
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: amendment-route-edge-and-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: go-recorded-entry-by-label
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cardless-entry-and-gate-coverage-unchecked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: readrun-park-mark-without-pair
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ahead-of-lost-in-board-writes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: wait-path-aligned-tip-unset
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dependency-await-merge-reuse-ambiguous
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: plan-ahead-record-yaml-unknown-keys
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: new-stuck-list-and-criteria
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: acceptance-criteria-gaps
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: new-settings-defaults-missing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: parked-term-collides-with-parked-driver
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: wait-ignores-later-added-dependency
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: not-for-now-bound-unsettled
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: resume-step-wrong-for-ahead-await
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-snapshot-inputs-after-wait-merge
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobby-view-waiting-list-sentence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: parked-run-count-unbounded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: owned-elsewhere-exemption-source
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The weight is in two areas.
One is the new rows' re-entry and exit paths: the drift re-capture, repeated steps, the over-cap Stuck, and the merge's reuse and aligned tip.
The other is the new `Parked` state: its act answer, how its mark is committed and cleared, and who can read it.

`not-for-now-bound-unsettled` is a question for the run's parent.
