```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that fails when that behaviour breaks.

**Per-behaviour list**

1. **Resume on a paused, go-seeded run with no driver spawns a driver that runs Discussion-Write (Tapestry way forward).** The `Tapestry` row of `TestRecordSeedStuck_ResumeRunsDiscussion` pins it. After the goto the run is `paused` (`internal/shedengine/goto.go:135` sets `StatePaused`), and only the resume's spawn can make it `running` (`internal/loomcli/resume.go`, the `!driverLive` / `DriverGo` branch). So the final `waitForCurrentProducer` fails if the resume spawns nothing.
2. **Resume on the re-seeded jacquard run after `lym loom start`.** None. The `ReseededJacquard` row waits for Discussion-Write `running` after `start` (`smoke_recordseedresume_test.go:273`), so the status the post-resume wait reads (line 280) was already written by the driver `start` spawned. The resume takes the `StateRunning` "already running" no-op path (`resume.go`, `if status.State == shedengine.StateRunning { if driverLive || runLockHeld || driverLockHeld { succeed(...) } }`). The row checks only exit 0. A resume that did nothing but exit 0 passes, and so would the row with the resume deleted. Nothing pins what the resume does in this case, not even its envelope message.
3. **Moved helpers (`seedGoRun`, `plantStuckAtRecordSeed`, `readRunStatus`, `runLymVerb`, and `jacquardVerbTimeout` renamed `lymVerbTimeout`).** The existing tier-1 tests in `jacquardrecord_integration_test.go` cover them (`TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion`, `TestDecisionAdd_JacquardRunTakesTheRecordSeedPath`), and the new test uses them too. The bodies are byte-identical apart from the constant's name (diff lines 17–79 against 112–167), so no new coverage is needed.
4. **`holdDiscussionWriteRunning`'s local layers taking effect.** Covered indirectly. Without the 600 s window the row would stay in flight only about 2 s (`smoke_test.go:236-238`), and the `ReseededJacquard` resume could then meet a driver settling a failed launch. But nothing asserts the layer took effect. This is test support code, so it is not a gap.

**Findings**

- **F1**
  - Severity: MEDIUM
  - Class: design
  - Location: `internal/loomcli/smoke_recordseedresume_test.go:268-280` (`ReseededJacquard` row)
  - Summary: the post-resume assertion cannot fail because of the resume. The run is already `running` Discussion-Write from the driver `start` spawned, which the wait at line 273 confirms before the resume runs, and the resume is a no-op success. So the row does not show what its name, `ResumeRunsDiscussion`, and its doc comment ("After the resume each run shows Discussion-Write running") claim for this case: that this run runs Discussion on resume.
  - Fix options:
    - Assert the resume's envelope, `"the run is already running"` or the spawn message, so the row pins which path the resume took.
    - Or restate the row's claim and its doc so they cover only what it shows.
  - Evidence:
    - `smoke_recordseedresume_test.go:268-280`
    - `internal/loomcli/resume.go`, the StateRunning branch: `succeed(map[string]any{... "message": "the run is already running"})`
    - `_lym/landing/summary.md`: "The re-seeded case's resume then finds a running run and is a no-op success."

Tool calls: none. My inherited context already held every file this lens needed.
