```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff changes, I ran a concrete case through it step by step.

## Per-function list

- `nextPauseEpisode`, covered and running, with no previous episode: `Before` nil and `HandBack` nil. Correct.
- `nextPauseEpisode`, covered, an earlier episode not yet lifted, then the run fails at S: `S != Before`, so `HandBack` = S. Correct.
- `nextPauseEpisode`, run halted at S before the pause, then covered, then lifted: `Before` = S. `stoppedWhileCovered` is false because `StoppedAt` is earlier than `PausedSince`, so there is no hand-back and the episode is dropped at the lift. Correct.
- `nextPauseEpisode`, stopped after the pause began but before the dobby's first tick under it, with a history entry: `HandBack` = S. Correct.
- `nextPauseEpisode`, the same stop but leaving no history entry: `StoppedAt` is the older entry, so there is no hand-back and the run is never resumed. The summary says this is deliberate; it is a gap against D4, filed below.
- `nextPauseEpisode`, stopped in the same second as the pause and first seen already stopped: the run is missed (precision, filed below).
- `nextPauseEpisode`, second pause before the lift is answered, run still at S: the `sameStop(stop, previous.HandBack)` arm keeps the hand-back. Correct.
- `nextPauseEpisode`, second pause after the run moved to S2: the default arm rebuilds the episode from S2. Correct.
- `nextPauseEpisode`, hub and slug entries overlapping, hub lifted while the slug entry stands: still covered, so no lift. Correct.
- `nextPauseEpisode`, a hold seen on any covered tick: `Held` stays set, and the uncovered branch drops the episode. Correct.
- `nextPauseEpisode`, a hold set and lifted by a slug resume between two ticks while a hub pause stands: `Held` is never set, so the lift resumes a run the orch held (filed below).
- `nextPauseEpisode`, a stop made while covered that the pause did not cause (awaiting, blocked, failed): it counts as the hand-back and gets resumed (filed below).
- `nextPauseEpisode`, done run: returns nil. Correct.
- `liftResumeOwed` and `liftResumable` for each verdict:
  - act on a failed run: resumable.
  - wait/paused with no intent: resumable.
  - paused by intent, or reason `held`, `pause_covers` or cancelling: not resumable.
  - driver lock held, or work already on its parent: not resumable.

  All correct.
- `planLiftPass`:
  - At the lift tick: `liftPending` is deleted after `triggerFor`, so `trigger.Lift` is still true and a full pass goes out.
  - On probe ticks after a refused pass: retried.
  - While a pass is in flight: none.

  Correct.
- Retry after the pass: batten resuming from failed rewrites its state to running, so `stopOf` is nil and the episode is dropped. Driving then goes through `planPass`. Correct.
- `drivePasses`, busy flag with the probe lift check: correct.
- `recordPauseEpisodes`:
  - A run with no record and no episode gets no record.
  - A record whose episode ends gets `Pause` = nil.
  - The nil map is handled.

  Correct.
- `newestEntryAt`:
  - Empty history gives zero.
  - An unparsable time gives zero.
  - `LastAt` wins over `At`.

  Correct. The precision issue is filed below.
- `DobbyRuns`, new fields: `PausedSince` is zero when uncovered, and `PauseHold` comes from `CoverageOf`. Correct.
- `CoverageOf`, `HoldReason`: live entries that cover the slug count; a resumed entry or another slug's entry does not. Correct.
- `heldLine` and `CoveredError` with a hold reason: they name the reason and the slug's resume. Correct.
- `Pause`:
  - A hold with no slug is refused before anything is written.
  - A hold over a live entry sets the reason, reports `AlreadyPaused` and skips `Added`.
  - A new slug entry carries the reason.

  Correct.
- `Resume`:
  - With no slug, hold entries are kept.
  - With the slug, the hold is lifted.
  - With no slug while the adopt hold stands, the bolt-hold case wins first.

  Correct.
- `SyncBoltHold`, a hold with a reason after the adopt hold clears: `keepAsHold` sets caller `dobby`, clears `Machine` and keeps the sessions. Correct.
- `SyncBoltHold`, the entry's slug holds its parent lock: it becomes a hold entry. Correct by design.
- `SyncBoltHold`, the adopt hold moves to another machine: `Lift` and then `Pause` with `own.HoldReason`. The success path is correct; the failure path is filed below.
- `keepAsHold`, entry gone or changed: the record is left alone, but the slug is still added to `report.Holds` (filed below).

## Findings

1. MEDIUM, design. `internal/dobbyengine/pauselift.go:200-236` (`nextPauseEpisode`). Any stop the run makes while covered counts as the hand-back, whatever caused it. That includes a planned hand-off halt (`awaiting`, `internal/shedengine/status.go:18`), a block, or a failure unrelated to the pause. The lift then resumes it, and `checkRunStatus` resumes awaiting, blocked and failed states silently (`internal/battencli/arm.go:540`). D4 limits the resume to "the hand-back for that pause", and its Bound to "only from that pause's hand-back". Evidence: `pauselift.go:228-233`, `internal/shedengine/status.go:18,28`.

2. LOW, design. `internal/dobbyengine/pauselift.go:234`. The `Held` mark comes only from what the dobby sees on its ticks. Take a run under a hub pause the dobby has already seen. If the orch sets a hold and lifts it with `lym tender resume <slug>` between two ticks, `Held` is never set, and lifting the hub pause resumes the run. D4 says that after the slug resume the run waits for the orch or the operator. Evidence: `pauselift.go:234`, `internal/tenderengine/resume.go:165-167`.

3. LOW, design. `internal/dobbyengine/pauselift.go:189-191` with `internal/battencli/dobbyreads.go:347-363`. History times are written by `nowRFC3339()` (`internal/shedengine/run.go:363`), which looks second-precision. `PausedAt` keeps sub-second precision. If the dobby's first tick under the pause sees a run that stopped in the same second the pause began, `StoppedAt.Before(PausedSince)` is true and that hand-back is never resumed. Evidence: `run.go:363`, `pauselift.go:190`.

4. LOW, design. `internal/dobbyengine/pauselift.go:224` with `internal/shedengine/run.go:751`. Suppose a stop leaves no history entry (F37's launch never ready, agent died) and happens before the dobby's first tick under the pause. `StoppedAt` is then the older entry's time, so the hand-back is never resumed. The summary calls this deliberate, but it drops a D4 hand-back for the commonest entry-less stops. Evidence: `pauselift.go:224-226`, decision record F37 entry.

5. LOW, design. `internal/tenderengine/bolthold.go:95-105`. When the adopt hold moves machines, a bolt-hold entry carrying a hold reason is lifted first and then rewritten through `Pause`. If `Pause` fails, the orch's hold and its reason are gone: there is no live entry, and the sessions already got resume lines. That contradicts the function's own doc, that a failure "leaves that slug's entries as they are" (`bolthold.go:68`). Evidence: `bolthold.go:97-105`.

6. NIT, design. `internal/tenderengine/bolthold.go:110-115,134-145`. `keepAsHold` changes nothing when the entry is no longer live, or is no longer a bolt-hold entry. It still returns nil, so `report.Holds` lists a slug whose entry was never turned into a hold. Evidence: `bolthold.go:138`, `pause.go:300-302` (`sameEntry` matches scope and pause time only).

Tool calls:
1. Grepped `internal/shedengine` for how history `At` and `LastAt` are written, `internal/tenderengine` for the `sameEntry` definition, and `internal/shedengine` for where `StateAwaiting` is set. My context had none of the three, and they decide the precision case, the `keepAsHold` match and the awaiting resume.
