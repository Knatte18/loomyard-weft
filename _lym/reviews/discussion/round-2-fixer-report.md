---
dispositions:
  - id: F17
    disposition: fixed-differently
    reason: "The ordering and fail-closed rule are as proposed, but the refusal does not always name a retry: once the dobby has cleared the record, every retry fails the same way, so the refusal names the strand's end then, matching D5's existing guard, and a retry otherwise. The acceptance row sits in a boardcli test, since `lym board intake list --full` lives in internal/boardcli/intake.go:74."
  - id: F18
    disposition: fixed-differently
    reason: "The prime's level is recorded each tick and a full-since time is stored as proposed. Holding every unseen note created before the full-since time would also hold, for good, an unlisted note filed under `full` before a short dip of the prime, so a full-left time bounds the hold to notes created since the prime left `full`. The proposed dobby-down sentence holds only when the prime changed level during the outage; a gap rule holds every unseen bug note created since the last tick when a tick comes more than two tick intervals after it, which also covers a beam switched to `full` while no dobby ran."
  - id: F19
    disposition: fixed-differently
    reason: "Fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded`, and `syncBoard` and `pullBolt` append them, as proposed. `pushOwnerCommit` (internal/boardengine/ownerset.go:397) also pushes through `PushRecorded` and replays on rejection, so it appends too, and the pusher's step reports progress so its next pass pushes the lines."
  - id: F20
    disposition: fixed
---

# Round 2 fixer-report — discussion

## Changes

- **F17** (D5, `_lym/discussion/decision-record.md`), fixed differently.
  A read from an intake strand writes its verdicts into the intake record before it prints issue text or writes the board.
  A read whose verdict write fails prints nothing and writes nothing.
  Its refusal names the strand's end when the record no longer names the strand, and a retry otherwise.
  The proposal's retry-only way forward is not used: a strand that has outlived its record would retry forever.
  The new acceptance row is a tier0 boardcli test.
- **F18** (D6), fixed differently.
  The dobby records the prime's resolved `beam.autonomy` on every tick and stores a full-left time and a full-since time.
  The held set takes three groups of unseen bug notes:
  - those created between the full-left and full-since times, or every one before full-since when no full-left time is stored;
  - those that were no bug note on the last tick, the existing rule;
  - after a tick gap longer than two intervals, those created since the last recorded tick.
  The proposed rule, holding every unseen note created before full-since, would also hold for good a note filed under `full` before a short dip of the prime.
  The proposed dobby-down sentence covered only a prime-level change during the outage.
  Two acceptance rows were added under the D1–D6 bullet, the proposed one and one for the dip.
  Q7 in the support log is updated.
- **F19** (D9), fixed differently.
  Fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` as well as from the pulls.
  Three callers append one event per change after the pull or push returns, under D8's bounded wait: `syncBoard`, `pushOwnerCommit` and `pullBolt`.
  `pushOwnerCommit` was added beyond the proposal because it also pushes through `PushRecorded` (internal/boardengine/ownerset.go:399).
  The pusher's step reports progress, so its next pass pushes the appended lines.
  Pulls and pushes outside `boardengine` and `beamcli` only log.
  The fact the review left unverified holds: `retryBoltPush` → `replayBoltOntoUpstream` → `replayBolt` fills the same `ReplayOutcome` the pulls do, and `logReplay` logs its Lost and Refused fields (internal/fabricengine/pushclassified.go:1159-1180, internal/fabricengine/bolt.go:506).
- **F20** (D8), fixed as proposed.
  Every append commits its own line, staging the event file alone, before it releases the board write lock.
  The write section does so after its save and render, and every other caller does so in its bounded hold.
  The commit goes through a new `fabricengine` Bolt verb that takes no lock.
  `Bolt.CommitWritten` and `Bolt.Commit` are named as not used.
  The dirty-file sentence is replaced with the proposed one, and with git off the line is written and not committed.
  On the fact the review left unverified: the write section runs no git today (internal/boardengine/board.go:98-226, which only spawns the pusher), so the change adds one single-file git commit to every board write.
  Its cost was not measured.
  The Constraints line now says every append commits the event file, so event-only commits need the event replayer.
- The Scope list names the new `fabricengine` verb and the losses `Bolt.Push` and `Bolt.PushRecorded` return.
- The support log has a Round 2 entry under Review rounds.

No tests were added or changed, since the target is a decision record, so the red-check rule does not apply.

## Self-check

- fix-consistency, LOW: Scope omits the new fabric work. Fixed as proposed: Scope bullet added.
- fix-claims, MEDIUM: D6's "never come due at once" fails for a beam switched to `full` while no dobby ran. Fixed with own change: the tick-gap rule holds every unseen bug note created since the last recorded tick.
- fix-claims, LOW: "the owner writes' push" is narrower than `pushOwnerCommit`. Fixed as proposed: named `pushOwnerCommit`.
- fix-proposal, MEDIUM: the full-since rule holds, for good, unlisted notes filed under `full` before a dip of the prime. Fixed as proposed: a full-left time bounds the hold, and an acceptance row was added.
- fix-proposal, LOW: D8 ignores git off. Fixed as proposed: with git off the line is written and not committed.
- fix-way-forward, MEDIUM: a retry never progresses for a strand that outlived its record. Fixed as proposed: the refusal names the strand's end then, and a retry otherwise.
- fix-way-forward, LOW: the `intake list --full` row cannot run in a boardengine test. Fixed as proposed: the row is a tier0 boardcli test.

## Disputed

None.

## Deferred

None.

## Rulings

None.
