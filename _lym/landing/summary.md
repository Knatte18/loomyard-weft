# Keep a live run's prebuilt lym; name only the fixer's spent-halt commits

This change fixes two faults that each halted a landing for the wrong reason.

## The prebuilt store pruned a binary a live run still used

`storePrebuilt` (`internal/gaterun/prebuild.go`) marked a stored binary as used once, when a run took it.
`pruneStore` then removed every other entry whose modification time was more than `prebuiltRetention` (2h) old.
Nothing told the prune which binaries live runs still held.
A suspended or hibernated host ages a binary that a run still uses, so a gate in another worktree could delete it mid-run.
Every test that ran `lym` then failed with `lymbin: the prebuilt lym binary is missing or not executable`.
The removal was never logged.

- **Hold per run.** A run takes a shared lock on a hold file beside the stored binary (`<entry>.hold`, path from `lock.TrackedFileLockPath`).
  It holds the lock until the cleanup that `PrebuildLym` returns, which both callers already defer.
  The prune removes an entry past its retention only once it takes that lock exclusive, so a held binary stays however old it looks.
  An old hold file is pruned the same way, under its own lock.
  A run that takes its hold on a hold file the prune is removing sees the file gone after locking and locks a fresh one.
- **Logging.** Each pruned entry is logged, and so is each entry kept past its retention because a live run holds it.
- **A vanished binary judges no code.** A failed tier run whose prebuilt binary is gone once its commands end prints and logs a new line, `gateslot.PrebuiltLostLine`.
  It does so in `gatecli`'s `runInvocations` and in `gaterun.RunAttempt`, which a farm runs.
  `verifytree` marks such a log `PrebuiltLost` and counts it in `Result.Unjudged`.
  The landing gate's `checkResult` runs such a call once more before any fixer, as it already did for a gate config refusal.
  A rerun that loses its binary again halts with the new halt kind `prebuilt-lost`, which is transient, and spends no fixer attempt.
  A detached run's cold fixer skips such a run too.

## The spent halt named commits the fixer never made

`endSpent` (`internal/landingshed/finalize.go`) named the fixer's commits as the range from the attempt record's `Baseline` to the current task HEAD.
A Finalize entry resumed after the first spent halt still read that HEAD.
After a parent merge, the range grew to cover the merge and every commit made after the fixer ended.

- After each fixer turn, the fixer loop writes the HEAD the turn ended at into the attempt record's new `FixerHead` field.
- The spent halt names `Baseline..FixerHead`.
  It names no range when no fixer turn of the entry ended, or when the range is empty.
- `rebaseAfterParentMerge`, which moves `Baseline` past a parent merge onto a let-through change, clears `FixerHead` with it.

## Design decisions

- The hold is an OS file lock, not a lease file with a time.
  A lock dies with its process, so a crashed run leaves no stale hold, and no clock is read across a suspend.
- A lost binary leads to one rerun at Finalize rather than a rerun inside `lym gate test`.
  The hold keeps the binary from vanishing in the first place, so the line is a safety net; the rerun gets a binary of its own.
- `gatecli/tierrun.go` sat over the file length cap, so its empty-tier check moved unchanged to `gatecli/emptytier.go`, beside the existing `emptytier_test.go`.
  The file now sits under the cap, and its ratchet entry is removed.
  `finalize.go` shrank, and its ratchet entry dropped to 1701.

## Tests

- `gaterun`: a held entry survives a prune past its retention and is pruned once released.
  A missing entry is reported as not held.
  `LostPrebuiltLine` names only a missing binary.
- `verifytree`: a log holding the prebuilt-lost line yields `PrebuiltLost` and an unjudged result.
- `landingshed`: a lost binary reruns the call once, and a pass passes the gate; a second loss halts with no fixer.
  `prebuilt-lost` is a transient halt kind.
  A spent entry resumed after a parent merge names only `Baseline..FixerHead`.
  An entry whose fixer ended no turn names no range.
  A spent cap records the last turn's head.

## Merge danger

**Door:** two-way
**Blast radius:** gate
