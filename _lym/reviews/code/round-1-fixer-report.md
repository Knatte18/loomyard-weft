---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed stub returns started on its first call whenever that call happens, so a single now() call moved after the first push would still pass; the stub keys on whether a push has run instead."
  - id: F6
    disposition: fixed
---

## Changes

- F1: three rows and a `drive` setup in `TestChecklistPoll_WaitLineKeepsTheNoteText`, over a failed status at `Build`: a live driver's record, a gone driver's record and an unreadable record.
  The lock is taken with the existing `holdTestLock` helper, which creates the lock's directory, so the fix's unverified point about `lock.AcquireWriteLock` does not arise.
  The record's start is 2h5m30s back, so the whole line is compared exactly.
- F2: replaced the design-decision bullet in `_lym/landing/summary.md` with the proposed text.
  `loomStatusExtras` confirms the premise.
- F3: "four and a half" is now "five and a half" in `_lym/landing/summary.md`.
- F4: new `TestReviewWaitingFor_LockWaitOrder` in `reviewstatus_test.go`.
  The unverified point holds: `hubgeom.GateSlots` only builds a struct, so a bare temp location works.
  From the self-check it also writes a live verify marker, so the push lock wait's place ahead of the verify is pinned.
- F5 (fixed differently): the clock stub in `TestPushRidingOutBusyLock` returns `started` until a push has run and `started.Add(time.Hour)` afterwards.
  Not made: the proposed first-call/later-calls stub, for the reason in the frontmatter.
- F6: the spec's list of note sources names the push lock wait record.

After a gate finding, the doc comment of `TestReviewWaitingFor_LockWaitOrder` is rewritten as two sentences, one per line, in its own commit under F4.
It changes no assertion.

`lym loom validate-description` passes after the summary edits, and `lym gate test ./internal/loomcli` passes on the final tree.

### Red-checks (tier 0)

- `TestChecklistPoll_WaitLineKeepsTheNoteText`: with the `driverGone` filter inverted, `FailedWithALiveDriverWaiting` and `FailedWithAGoneDriversRecord` failed.
  With a read error returning the record, `FailedWithAnUnreadableRecord` failed.
- `TestReviewWaitingFor_LockWaitOrder` (named `...ParentLockWaitAheadOfPushLockWait` at the first check): with the push lock link removed from the chain, the first assertion got an empty note.
  With the verify moved ahead of the push lock, it got the verify note.
- `TestPushRidingOutBusyLock`: with `now()` moved after the first push, the three busy-lock subtests failed on a start an hour late.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW (push lock ahead of verify unpinned by the F4 test): fixed as proposed, in its own commit under F4.
- fix-affected-set, LOW (the status spec says `waiting` is absent outside `running`, against the driver's network wait): fixed as proposed, in its own commit under F2.

## Disputed

## Deferred with reason

## Rulings
