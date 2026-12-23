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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

All nine findings are fixed.
The last `lym gate test --guards` call over the changed packages of each commit group passed.

## What changed

Commits: `eca8d7073` (F1, F2, F3, F4, F7, F8, F9), `deac1c0ac` (F5), `351dec088` (F6), and one later commit for the self-check.

- F1: the record file is opened by a per-platform `openRecordFile`, with `O_NOFOLLOW` and `O_NONBLOCK`, and only a regular file is taken.
  `ReadHolder` opens through it too, since it read the same tent-writable path while following links.
  The comment on `Lock.record` is corrected.
- F2: a holder is recorded on Linux only, stated in the `oslock` package comment, `HolderNote` and the change description.
  Read to confirm the premise: gofrs/flock's `flock_windows.go` locks one byte at offset 0 with `LockFileEx`.
  Nothing was run on Windows; `GOOS=windows go vet` of `internal/lock` and `internal/lock/oslock` passed.
- F3: `Holder` gained `PIDNamespace` and `StartTime`, and `HolderNote` translates the pid or says it could not be checked.
  `oslock` now imports `internal/proc`, and its row in `testmainClosure` admits it.
- F4: the named waits now quote the holder; batten's go through the optional `battenshed.PrimeLock.Holder`.
  The change description lists the waits left without one.
- F5: `newestScratchModTime` in `internal/battencli/cleanup.go` leaves lock files out of an orphan's age.
- F6, F9: comments corrected.
- F7: the comment on `holderCommandLimit` and the change description no longer claim a message body stays out.
- F8: the note says `no holder is recorded`.
  Read to confirm F6's premise too: `heldTickets` probes with `TryAcquireReadLock`.

Red checks, each run with the covered line broken and then restored:

- `TestTryAcquireWriteLock`, with `O_NOFOLLOW` removed: the link's target read back holding a record.
- `TestAcquireWriteLockWithin`, shared-holder row, with the `Truncate` in `Release` removed: the note named the test process.
- `TestCleanup`, orphan row, with the lock-suffix skip removed: the `relocked` orphan was kept as fresh.
- `TestFlow_Retile/AHeldLockMovesNothing`, with the note removed: the refusal ended in `()`.

The `runtime.GOOS` branch added to `TestAcquireWriteLockWithin` is not red-checked, since it only changes the expectation off Linux.

## Self-check

- fix-code-correctness, LOW (holder row expects a record off Linux): fixed.
- fix-code-consistency, MEDIUM (F4 missed bounded waits): fixed.
  The window placement and script locks, batten's cancel, driver and run locks and the removal's run lock wait now name the holder.
- fix-code-consistency, LOW (the omissions bullet named only `ProbeGrace` waits): fixed.
- fix-code-consistency, LOW (stale comment on the create producer's stuck reason): fixed.
- fix-proposal, LOW (same holder row as the correctness finding): fixed.

The consistency fork left the F1, F3 and F6 sets unchecked.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
