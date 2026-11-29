---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: Any stop made while a pause covered the run still counts as that pause's hand-back, including an awaiting hand-off or a block or failure the pause did not cause, which the lift then resumes; D4 limits the resume to the hand-back for that pause, and no added entry rules on this
    fix: "The parent chooses between two options. (a) Accept that every stop made while covered is the hand-back, and record that reading. (b) Narrow the hand-back: in nextPauseEpisode exclude stops whose State is awaiting (shedengine.StateAwaiting, internal/shedengine/status.go), and count a failed or blocked stop only when batten raised it as a pause refusal, through a named kind on the status, never by matching message text; the status carries no such kind today, so option (b) needs it built first (unverified beyond internal/battencli/arm.go and drive.go, which render the pause refusal)."
  - id: F2
    carries: F14
    severity: LOW
    class: decision
    location: internal/dobbyengine/pauselift.go#nextPauseEpisode
    summary: A stop that leaves no history entry, such as launch never ready or agent died, made before the dobby's first tick under the pause, is still never resumed, since StoppedAt is the older entry's time; no added entry rules on this
    fix: "The parent chooses between two options. (a) Accept the gap, as the change description states under its design decisions. (b) Fall back to batten's status file modification time (RunView.StatusModified, internal/dobbyengine/passes.go) when it is later than StoppedAt in stoppedWhileCovered. This risks counting a stop made before the pause whose status file a later write touched; unverified which writes touch the status file of a stopped run."
prior:
  - id: F1
    status: resolved
    answer: CoveredError and heldLine now test BoltHoldCaller first; with a hold reason they name the adopt's hold, then `lym tender resume <slug>`, which Resume accepts once the hold no longer stands, before or after SyncBoltHold turns the entry into the dobby's hold entry.
  - id: F2
    status: resolved
    answer: TestCoveredError and TestWaitUncovered carry rows asserting the exact hold and bolt-hold-with-reason messages.
  - id: F3
    status: resolved
    answer: Coverage.HoldLiftedAt, RunView.HoldLiftedAt and PauseEpisode.Since mark a hold set and lifted between ticks or while the dobby is down, and the ARunWhoseHoldWasSetAndLiftedBetweenTwoTicks row pins it.
  - id: F4
    status: open
  - id: F5
    status: resolved
    answer: orch-role.md item 2 names the second exception, with the hold and the pause intent as the cases that still wait for the orch.
  - id: F6
    status: resolved
    answer: The DobbyRuns test reads PausedSince, PauseHold, HoldLiftedAt and StoppedAt from a written pause record and status, with LastAt over At and a zero on a parse failure.
  - id: F7
    status: resolved
    answer: ALiftPassThatLeavesTheRunRunningHandsItToNormalDriving pins the episode drop and the next probe tick's continue pass.
  - id: F8
    status: resolved
    answer: The blast radius reads hub.
  - id: F9
    status: resolved
    answer: boltHoldRefusal, the resume help, the BoltHoldCaller comment, pauserecord's doc, RunView.Held and the overview all carry the hold-reason exception or the --hold flag.
  - id: F10
    status: resolved
    answer: The machine-move path rewrites an entry carrying a hold reason in place through rewriteBoltHold, and the AHoldOfAnotherMachineMovesInPlace row asserts its pause time, sessions and reason.
  - id: F11
    status: resolved
    answer: Rows pin the reached-parent, cancel, driver-lock and other-wait refusals, and TestNextPauseEpisode_DropsTheEpisodeOfADoneRun pins the done-run drop; the fixer's reason for a direct test holds, since drivePasses deletes a done run with no pass in flight before the episode is read.
  - id: F12
    status: resolved
    answer: TestPause_AnAlreadyPausedSlugAnswersAlreadyPausedAndKeepsItsEntry runs `pause <slug> --hold <reason>` through the CLI and asserts the live entry's hold reason.
  - id: F13
    status: resolved
    answer: stoppedWhileCovered compares against PausedSince truncated to the second.
  - id: F14
    status: open
  - id: F15
    status: resolved
    answer: rewriteBoltHold returns whether it changed an entry, and SyncBoltHold reports a slug under Holds or Written only then.
---

### [MEDIUM] Every stop made under a pause counts as its hand-back (carries F4)

**Location:** `internal/dobbyengine/pauselift.go#nextPauseEpisode`

**Issue:** The covered branch takes any stop other than `Before`, or `Before` itself when `stoppedWhileCovered` holds, as the hand-back, whatever its state or cause.
A block, a failure or an awaiting hand-off the pause did not cause is resumed once at the lift, which skips the orch's judgment that orch-role.md item 2 asks for.
The record limits the resume to "the hand-back for that pause" and matches it to the entry by scope; whether any stop under that scope is that hand-back is the parent's call, and the record has no added entry since round 1.

### [LOW] An entry-less stop made before the dobby's first tick under the pause is never resumed (carries F14)

**Location:** `internal/dobbyengine/pauselift.go#nextPauseEpisode`

**Issue:** When the dobby first sees the run already stopped, the hand-back rests on `stoppedWhileCovered`, which reads the newest history entry's time.
A stop that appends no entry leaves that time at the older entry, so the run reads as stopped before the pause and waits for the orch.
This errs on the safe side, and the change description states it; the parent has not ruled on it.

## Notes on the focus entries

- Hold reason by caller: a plain hold entry names `lym tender resume <slug>`, which Resume's slug arm lifts, a hold included.
  A bolt-hold entry with a reason names the adopt's hold first, then the slug's resume; Resume refuses that slug only while the hold stands, and once it clears it lifts the entry whether or not SyncBoltHold has turned it into the `dobby` entry yet.
  A hold set over an operator's slug pause sets the reason on that entry, and `TestPause` pins both that case and the bolt-hold case.
  `boltHoldRefusal` now names the hold-reason clause for every bolt-hold entry, though it cannot see whether this entry has a reason; the text is true for both cases, so I raise nothing on it.
- Holds between ticks or while the dobby is down: a hold entry seen at a tick marks the episode held; one set and lifted unseen shows in `HoldLiftedAt` against `Since`, which the resumed entries keep for `Retention` (seven days).
  A hold set, stopped under and lifted with no episode recorded leaves `previous` nil, so the lift resumes nothing.
  A dobby down for longer than `Retention` through such a hold would lose it; that is past any realistic outage and not a defect.
- Stop times: the one-second truncation counts a stop made in the pause's own second before the pause; the change description names that trade-off, and the window cannot hold an orch-reacted pause.
- `SyncBoltHold`: after a machine move an entry with a reason keeps its pause time, sessions and reason and is reported under `Written`; after the hold clears it becomes the `dobby` entry with no machine and is reported under `Holds`; a failed step is joined into the error and leaves the entry; an entry changed underneath is left and not reported, as the doc comment says.
- Tests: `lym gate test ./internal/dobbyengine ./internal/pauserecord ./internal/tenderengine` passed at tier0, 965 tests and no failures.
  The not-parked lift resume, each `liftResumable` refusal, the done-run drop, the DobbyRuns fields and `pause <slug> --hold` each have a test that fails if the behaviour breaks.
- Texts: orch-role.md, the pause and resume help, docs/overview.md, the bolt-hold doc comments and the change description, its `hub` blast radius included, match the code.
