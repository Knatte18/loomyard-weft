# Card 18 — orch-cycle-flow

**Create:**
- `plan:internal/orchengine#TestWatcher_CycleFlow` -> `func TestWatcher_CycleFlow(t *testing.T)`

**Uses:**
- `internal/orchengine#newWatchEnv`
- `plan:internal/orchengine#watchEnv.withCompaction`
- `internal/orchengine#fakeCreel`
- `internal/orchengine#LoadState`

**After:**
- `16-orch-rig`

**Intent:**
Add the watcher's `tier0` cycle flow over the rig (D4): a reading over threshold, the handoff, the clear or the compaction, and the resume.

`TestWatcher_CycleFlow` goes in `internal/orchengine/watcher_test.go`, a table of three rows, each driven tick by tick through `Watcher.Tick`:
- a clear cycle: a reading over the threshold injects the handoff, persisted before it is typed; the handoff file arrives; the clear, the skill reload and the pointer are typed in order; the resume turn ends and the watcher is idle again;
- a compact cycle, over `withCompaction`: the same reading enters compacting before typing; the boundary lands after the entry and idle; the plugins, skills and pointer naming the note are reloaded; the watcher is idle with the hold released;
- a requested cycle: a cycle request below the threshold runs the clear cycle with no grace and clears the request.
Each row asserts what the package records or sends: the phases the saved state takes, read with `LoadState`; the injects and posts `fakeCreel` records, in order; the session calls the fake session records.
It asserts no unexported field.
It holds the cases of `TestWatcher_HandoffCompleteClearsThenResumes`, `TestWatcher_AboveThresholdInjectsHandoffPersistedFirst`, `TestWatcher_ClearCycleReloadsSkillsThenPointer`, `TestCompact_PersistsCompactingBeforeTyping`, `TestCompact_CompletesOnBoundaryAfterEntryAndIdle`, `TestCompact_CycleReloadsPluginsSkillsThenPointerNamingTheNote` and `TestCompact_RequestedCycleClearsRequestAndCompactsAfterNote`, so card 20 may delete each one whose rule a row here holds.
It runs in about 0.3 seconds of one `tier0` run.
