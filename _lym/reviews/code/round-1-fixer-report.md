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
This session kept the earlier session's changes, which hold in the merged tree, and repaired what stopped its gate:
`internal/lock` declared 21 tests against a budget of 20.
`lym gate test --guards ./internal/lock` passed after the repair.

## What changed

Commits of the earlier session: `eca8d7073` (F1, F2, F3, F4, F7, F8, F9), `deac1c0ac` (F5), `351dec088` (F6) and `fee38bc4f` (F4, after its self-check).
This session's commit: `093896036` (F1's test).

- F1: the record file is opened by a per-platform `openRecordFile`, with `O_NOFOLLOW` and `O_NONBLOCK`, and only a regular file is taken.
  `ReadHolder` opens through it too.
  The comment on `Lock.record` is corrected.
  The symlink check is now part of an existing subtest of `TestTryAcquireWriteLock`, so the package declares no new test.
- F2: a holder is recorded on Linux only, stated in the `oslock` package comment, `HolderNote` and the change description.
  The earlier session read gofrs/flock's `flock_windows.go` to confirm the premise; nothing was run on Windows.
- F3: `Holder` gained `PIDNamespace` and `StartTime`, and `HolderNote` translates the pid or says it could not be checked.
  `oslock` imports `internal/proc`, and its row in `testmainClosure` admits it.
- F4: the bounded waits quote the holder; batten's go through the optional `battenshed.PrimeLock.Holder`.
  The change description lists the waits left without one.
  This session removed its mention of the login renewal lock and tenting's probe lock, which the merged parent branch no longer has.
- F5: `newestScratchModTime` in `internal/battencli/cleanup.go` leaves lock files out of an orphan's age.
- F6, F9: comments corrected.
- F7: the comment on `holderCommandLimit` and the change description no longer claim a message body stays out.
- F8: the note says `no holder is recorded`.

Red checks, each run with the covered line broken and then restored:

- `TestTryAcquireWriteLock`, this session, after the fold, with `O_NOFOLLOW` removed: the link's target read back holding a record.
- Earlier session: `TestAcquireWriteLockWithin`, shared-holder row, with the `Truncate` in `Release` removed: the note named the test process.
- Earlier session: `TestCleanup`, orphan row, with the lock-suffix skip removed: the `relocked` orphan was kept as fresh.
- Earlier session: `TestFlow_Retile/AHeldLockMovesNothing`, with the note removed: the refusal ended in `()`.

The `runtime.GOOS` branch in `TestAcquireWriteLockWithin` is not red-checked, since it only changes the expectation off Linux.

## Self-check

This session's three forks all reported, with no findings:

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; it left the F1, F3, F6 and F9 sets unchecked.
- fix-proposal: no findings.

The earlier session's self-check findings, all fixed then:

- fix-code-correctness, LOW (holder row expects a record off Linux): fixed.
- fix-code-consistency, MEDIUM (F4 missed bounded waits): fixed.
- fix-code-consistency, LOW (the omissions bullet named only `ProbeGrace` waits): fixed.
- fix-code-consistency, LOW (stale comment on the create producer's stuck reason): fixed.
- fix-proposal, LOW (same holder row as the correctness finding): fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
