---
round: 2
ledger:
  - key: cancel-aside-omits-park
    rounds: [1]
    status: resolved
  - key: tender-resume-cannot-lift-pause-on-parked-run
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: goto-settles-record-without-park-mark
    rounds: [1]
    status: resolved
  - key: batten-run-lock-admission-untested
    rounds: [1]
    status: resolved
  - key: resume-parked-once-per-process-reset-unpinned
    rounds: [1]
    status: resolved
  - key: clear-park-mark-crash-branch-untested
    rounds: [1]
    status: resolved
  - key: absent-working-record-keeps-committed-mark
    rounds: [1]
    status: resolved
  - key: undecodable-record-goto-way-forward-loops
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: goto-admission-locks-not-held-through-move
    rounds: [1]
    status: resolved
  - key: undecodable-committed-record-fails-readrun
    rounds: [1]
    status: resolved
  - key: shedengine-doc-goto-running-stale
    rounds: [1]
    status: resolved
  - key: shedverbs-doc-omits-goto-admit-running
    rounds: [1]
    status: resolved
  - key: pairteardown-doc-omits-park-mark
    rounds: [1]
    status: resolved
  - key: resume-parked-flag-wiring-unpinned
    rounds: [1]
    status: resolved
  - key: parked-over-landing-order-untested
    rounds: [1]
    status: resolved
---

Round 2 resolves every round-1 key except the two that wait on the parent's choice, and raises no new key.

The cancel of a parked run, the park-mark clear across record states, the goto admission locks and the test gaps are closed.
The goto's settle on a record with no mark is closed on the fixer's rebuttal, which the reviewer accepted.

Still open, both class `decision`:

- A paused parked run cannot be unpaused through `lym tender resume`.
- A goto over an undecodable plan-ahead record names itself as the way forward and fails the same way.
