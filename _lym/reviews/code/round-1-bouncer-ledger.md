---
round: 1
ledger:
  - key: board-pusher-other-waits-unbounded
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: other-bolt-pushes-leave-owed-record
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: ledger-clear-races-later-mark-owed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: sync-fails-landed-push-on-ledger-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: ledger-clear-test-step-duplicates-push
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pair-remote-owed-list-misses-push-lock
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger to carry forward.

The fix for the board pusher's livelock holds up on review.
`awaitDue`/`nextDue` re-read the clock between reads, so the pusher always saw itself as not yet due.
The fix also bounds the wait on `board.push.lock`, and the new test step shows the board clearing its owed entry once the board is level.

Two MEDIUM questions stay open.
Neither is design-class:

- **Decision (F1):** whether the remaining waits are acceptable as they are, or must also be bounded.
  Those waits are the board write lock, `pauserecord.Admit` and the push-round lock.
- **Scope (F2):** whether the other pushes of the Bolt branch should also clear the board's owed ledger record.
  Those are the configcli hub-wide config write and reconcile, the fabriccli shortname record and the config heal.
  The fabriccli sites may be limited by PATTERN-fabric-boundary.

The LOW and NIT items are local corrections:

- the ledger-clear race;
- Sync turning a ledger error into a failure after the push landed;
- the blast radius in the summary;
- a duplicated test step;
- the PATTERN-pair-remote wording.
