---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The cause is not established from the code or the incident's traces, so the takeover stays as the backstop. Closes with the parent's ruling on whether the backstop alone meets the Aim, or with a goroutine dump of a stalled holder taken before anything ends it. Evidence: in the loomyard hub every board pusher from 2026-12-09 11:43 CET found the lock held, 16 of them before that day's hibernate at 12:01 CET, so the stall seen there needed no suspend."
  - id: F2
    disposition: fixed-differently
    reason: "The fallback matches a pusher by its flags, not by the exact args of pusherRequest: the board pusher a board write spawns names the Bolt checkout as its worktree and carries the binary in its argv, so exact args would miss the incident's own holder. It also covers a stale record, and ends only processes registered over an hour ago."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed condition, last attempt older than the grace, holds for every stalled holder and so would limit nothing. A new ledger field, takeover_failed_at, times the back-off instead."
  - id: F5
    disposition: fixed-differently
    reason: "The holder writes its mark-wait time in awaitMark only, at entry and after each wake, and clears it on leaving. An awaitDue wait needs no heartbeat, since the ledger already tells its due time."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## What changed

- `efc36870b` (F2 to F7):
  - The holder record carries the start time, the time the lock was taken and the mark-wait time.
  - `endHolder` reports whether it ended anything, falls back to the registered pushers, and logs when it can end none.
  - The takeover is logged only once the second lock succeeds.
  - A takeover that ends nothing is written into the owed entry, and a start spawns none for an hour.
  - New tier1 test `TestLockOrTakeOver_EndsOnlyAStalledHolderProcess`, over a real child process holding the lock.
- `6c1585dad` (F8): the `lymdirs` docs name the holder record.
- `48bc8f756` (F9): the pusher bullet of `PATTERN-pair-remote` names the takeover.
- `1064cd1b1`: the self-check fixes below.
- `_lym/landing/summary.md` is updated to match and passes `lym loom validate-description`.

A defect found while testing F6, present before this round, is fixed in `efc36870b`.
An ended holder read as gone as soon as its main thread had exited, while other threads could still hold the lock.
The immediate second `Lock` then failed.
`endHolder` now waits up to five seconds for the lock to come free.

## Tests

`lym gate test` passed on the final tree: tier0 over `runpusher`, `loomcli` and `pushledger`, and tier1 over `runpusher`.

Red checks, each with the covered code broken and then restored:

- `AHolderThatJustTookTheLockKeepsIt` (F3): failed without the lock-age condition, with one holder ended.
- `AStalledHolderThatCouldNotBeEndedJustNowSpawnsNothing` (F4): failed with a shortened back-off, spawning a pusher.
- `AHolderThatCannotBeEndedIsRecordedOnTheEntry` (F4): failed with the note skipped.
- `ALandingHolderWaitingOnItsMarkKeepsTheLock` (F5): failed without the mark-wait case.
- `ALandingHolderThatStoppedWakingOnItsMarkIsEnded` (F5): failed with the mark-wait case answering unknown.
- `ALandingTargetThatPushedNothingWaitsOnItsMark` (F5): failed without the note of the wait.
- `AHolderThatRecordedNothing` (F2): failed without the fallback.
- `ABystanderAStaleRecordNames` (F7): failed without the start-time check, ending the bystander.
- `TheRecordedHolder` (F6): failed without the recorded path.

Not red-checked: the wait for the ended holder's lock.
Only a timing-dependent failure of `AHolderThatRecordedNothing` in one tier1 run showed the defect.

## Self-check

- fix-code-consistency, LOW, `Start` doc, `Run` doc and `PATTERN` bullet state the stall without the lock age: fixed.
- fix-code-consistency, LOW, `lym loom pusher` help states the same stale condition: fixed.
- fix-code-consistency, LOW, `settleLevelEntry` keeps `TakeoverFailedAt`: fixed.
- fix-proposal, LOW, the stale stall condition in sibling docs: fixed, with the first consistency finding.
- fix-proposal, LOW, a lost takeover race is recorded as a failed takeover: fixed.
  The stall is read again before the note, with no test, since the window needs a second pusher.
- fix-code-correctness, LOW, the same lost race: fixed, as proposed.

## Disputed

None.

## Deferred

- **F1, the stall's cause.**
  - Seen: in the loomyard hub the last board pusher that logged a push did so at 2026-12-09 11:42:12 CET (pid 958221).
    Every board pusher from 11:43 CET found the lock held.
  - Seen: the tenter hub shows the same pattern that day, the last logged push at 11:01 CET and held locks from 11:38 CET.
  - Not known: which process held the lock.
    A pusher that logs nothing at Info or above writes no trace file, so a silent holder leaves no trace.
  - Unverified candidates: an unbounded file lock (the push round's, the ledger's or a state lock),
    or a local git call, which has no wait delay, held open by a process that inherited its pipes.
  - A takeover now ends the holder, so the next stall loses its evidence unless a goroutine dump is taken first.

## Rulings

None.
