---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed DriverRecords.Session doc says the hooks write at the session's start and end. The codex engine records no SessionEnd (recordedHookEvents, internal/shuttleengine/codexengine/command.go), so the doc leaves the end out and names the writes both engines make. The change description also dropped its compaction claim, which codex does not hold either."
---

## Changes

- F1: `childDriverRecords` names the shuttle config module through `shuttleengine.ConfigSpec().Name`.
- F4: the prose in `dobbyengine` says the driver records decide, and `driveFacts.beatLive` is now `driverLive`.
  The two rows of `TestDobbyReadRules` that named a beat are renamed with it.
- F2: `DriverRecords.writtenWhen` replaces `lastSeen`: it reads the session only when the beat does not decide.
  `DriverLive` and `strandSeenSinceNone` use it.
  `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` gains a `sessionErr` field and the row
  `ADriverBeatThatDecidesIsNotHiddenByAnUnreadableSession`.
  Red-checked with the beat's early return removed: the new row failed with `HaltQuiet() = false, session unreadable`,
  and `ADriverBeatAfterTheNoStrandFindingUnspendsTheRevive` failed with it.
- F5: the docs in `battenshed` and `shuttleengine` and the change description say the hooks write as the session works.
  The change description says a long gap costs a probe pass at each probe tick.

Commits: one for F1 and F4, one for F2 and F5.
The guarded gate over `battencli`, `dobbyengine`, `battenshed` and `shuttleengine` passed before them.
The change description passes `lym loom validate-description`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description still said both readers take the newer of the two records: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
