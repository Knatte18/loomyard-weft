---
dispositions:
  - id: F21
    disposition: fixed-differently
    reason: "Parts (1) and the acceptance row are made as proposed. For (2) and (3) I did not use the proposed bound of twice `idleCeiling`, measured from the last recorded tick's time. The loop waits max(nextWait, probe, wakeFloor) (internal/dobbyengine/loop.go:722-726), so a probe interval set above one minute would make every idle gap pass that bound. The bound is now twice the longer of `idleCeiling` and the probe interval. The gap is measured from the time the last recorded tick ended, because the tick time is taken at its start (loop.go:673, 696), and a slow tick under `full` would otherwise hold the notes an intake agent filed while it ran."
  - id: F22
    disposition: fixed
---

# Round 3 fixer-report

## Changes

- **F21** (`_lym/discussion/decision-record.md`, D6, fixed differently):
  - The full-left time is now the time of the last recorded tick that read the prime at `full`. It is set on the first tick that reads the prime below `full`.
  - D6 now says that a note filed between that tick and the dip's notice is held on purpose.
  - The gap rule moved out of the triage-tick list. It now runs on every tick that records, at every level.
  - Each tick records the time it ended. The gap runs from the last recorded tick's end to this tick's start.
  - The bound is twice the longer of `idleCeiling` and the probe interval (`notice_probe_s`, default 30 s per internal/beamcli/dobbydeps.go:79). The reason is in the disposition above.
  - The D1-D6 acceptance criteria gained the row for a dobby restarted below `full`.
- **F22** (`_lym/discussion/decision-record.md`, D9, fixed as proposed):
  - `Bolt.Push` and `Bolt.PushRecorded` report the losses of every replay their retries ran, together with the push's error. PushRecorded retries the replay over the backoff (internal/fabricengine/bolt.go:133, 146).
  - `syncBoard` and `pushOwnerCommit` append on a failed push as well as on a clean one.
  - `pullBoltForCatchUp` is named as an appender.
  - On the unverified carrier question I read `Mutations` (internal/fabricengine/mutation.go:23) and `PushRecorded`, which already takes it. The plan writer still picks between the `Mutations` record and the return types, and Scope now says "report" rather than "return".
- Self-check fixes (`decision-record.md` Scope and D6/D9, `support-log.md`), listed in the Self-check section below.

## Self-check

- fix-consistency, LOW: Scope says the push verbs "return" the losses while D9 leaves the carrier open. **Fixed**: Scope now says "report to their callers".
- fix-consistency, LOW: the support log had no Round 3 line and no ledger entry for the new gap bound. **Fixed**: added a Round 3 line and Q11.
- fix-claims, LOW, and fix-proposal, LOW (merged): the catch-up's pull is not the dobby's alone, since `lym adopt` and a batten pass also run `HubCatchUp`. **Fixed**: the D9 lead now names the catch-up's Bolt pull and its three callers.
- fix-proposal, MEDIUM: a slow tick under `full` permanently holds the notes an intake agent filed meanwhile. **Fixed differently**: the fork's first alternative, keying the rule to a fresh start or a seen sleep, was not taken. Its second was: the gap is now measured from the last tick's end, and the sentence that accepted the slow-tick hold is replaced.
- fix-way-forward, MEDIUM: after a failed push, no pusher step pushes the event lines (internal/boardengine/sync.go:58-59 returns the error). **Fixed**: D9 now says those lines wait for the Bolt pusher that every append starts, per D8. The progress sentence is limited to a clean push.
- fix-way-forward, LOW: narrowing the closing sentence to "these four" left `boardengine`'s own pulls through `PullThenCommitWritten` (ownerset.go:51, 177; registrysetter.go:178; board.go:308) log-only, against the bullet's opening. **Fixed**: each `boardengine` caller of `PullThenCommitWritten` appends its pull's losses, and each loss is appended once.

## Disputed

None.

## Deferred

None.

## Rulings

None.
