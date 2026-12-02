```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, name the test that pins it or report that none does.

**Critical behaviour → pinning test**
- A fast-lane task never starts past `beam.max_runs`: `TestStartReady_FastLane/AFastLaneTaskNeverStartsPastMaxRuns` (`internal/dobbyengine/starts_test.go`, the diff's new rows).
- Only one task per fast-lane project goes ahead of the queue in a tick (so a project cannot grab several slots): `TestStartReady_FastLane/FastLaneProjectsTakeSlotsInQueueOrderOneTaskEach`, where `l1b` is not started.
- `beam.hub_max_runs`, task-limit and pause holds on lane-first tasks: the prefix runs through the one unchanged start loop, so the existing `TestStartReady_HubMaxRuns` (`starts_test.go:83`) holds the shared path. No lane-specific test is needed, and none is missing.
- Dry notice is posted once per episode, survives a restart (`State.DryLanes`) and re-arms: `TestStartReady_DryFastLane`.
- A lane is refused on a non-project and any value but `fast` is refused: `TestProjectRules_Membership` rows `LaneOnATask` and `LaneNamingNoLane`.
- A run-held project takes a lane change: `TestProjectRules_Membership/ALaneOnARunHeldProjectIsSetAndCleared`.
- Replay merges a lane change as a field (`replayFields` row `lane`): **none**.
- `DobbyTasks` fills `Lane` and `LaneBeam`: none. This only affects order, so it is not critical and gets no finding.

**Findings**

- **MEDIUM**, design, `internal/boardengine/replay.go:214`: no test fails if the `lane` row is dropped from `replayFields`, so a replayed lane write could be silently lost.
  - Evidence: `replayFields` (`replay.go:190-193`) is a hand-kept table. `replayFields.Changed` (`replay.go:711`) decides whether a replayed commit changes anything, so a missing row drops the write.
  - Nothing enforces that the table is complete: `internal/entrymerge/entrymerge.go` has no completeness check, and `internal/entrymerge/entrymerge_test.go:35` `TestTable` covers its own fixture only.
  - `internal/boardengine/replay_test.go` pins `project` and `order` merges (line 687) but has no lane case.
  - Fix: add a lane assertion to the existing replay test that merges a field change on a held entry (the project/order case around `replay_test.go:687`), not a new test.

**Narrow tests and tautologies**
- No narrow tests: `TestStartReady_FastLane` is table-driven, and `TestStartReady_DryFastLane` covers a separate multi-tick state behaviour that the order table cannot hold.
- No tautologies: every expected value is a literal.

**Tool calls**
1. Grepped battencli tests for `DobbyTasks`/`LaneBeam` and boardengine tests for `replayFields`, to find whether `DobbyTasks` and the replay table had tests; the manifest covered neither.
2. Grepped `replay_test.go` for a field-completeness check; replay tests were not in the manifest.
3. Grepped `entrymerge_test.go` and `replay_test.go` for a check that the table covers every field.
4. Grepped `replayFields` uses and `entrymerge.go` for enforcement, to confirm what a missing row does.

No throwaway repositories created.
