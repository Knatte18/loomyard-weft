---
round: 2
ledger:
  - key: board-pusher-other-waits-unbounded
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: other-bolt-pushes-leave-owed-record
    rounds: [1]
    status: resolved
  - key: ledger-clear-races-later-mark-owed
    rounds: [1]
    status: resolved
  - key: sync-fails-landed-push-on-ledger-error
    rounds: [1]
    status: resolved
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: ledger-clear-test-step-duplicates-push
    rounds: [1]
    status: resolved
  - key: pair-remote-owed-list-misses-push-lock
    rounds: [1]
    status: resolved
---

Round 1 fixed the pusher's livelock in `awaitDue`/`nextDue` and bounded the wait on `board.push.lock`.
It left two MEDIUM questions open: whether to bound the pusher's remaining waits, and which Bolt pushes must settle the owed ledger entry.

By round 2, every round-1 key except one is resolved:

- `SettleOwedPush` now runs after the configcli hub-wide pushes, the fabriccli shortname push and the config heal.
- The settle step checks the ledger entry and removes it only while its timestamps still match.
- `Sync` logs a ledger error instead of failing the push.
- The duplicate test step is merged.
- The summary's blast radius and the PATTERN-pair-remote line are corrected.

The open key is `board-pusher-other-waits-unbounded`.
Arbiter ruling arbiter-r1-97a875 turned it into a design requirement: bound the board write lock in `commitDirty` using the pusher's `lockWait`, and accept the waits in `pauserecord.Admit` and the push-round lock.
The code still takes the write lock without bound, and the summary's Design decisions still defend that.
The ruling has already chosen the approach, so the fix is local work: add the parameter, make the bounded acquire wrap `ErrPushLockBusy`, add a test step and update the summary.
