```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → pinning test**

1. `beam.hub_max_runs` key, template default 8: pinned by the `TestLoadConfig` defaults row (`defaultsWith` adds `HubMaxRuns: 8`).
2. A negative `hub_max_runs` is refused: pinned by the `TestLoadConfig` row "a negative hub_max_runs is refused naming the key".
3. `hub_max_runs` is classified in `ConfigSpec` `Categories`: pinned by `TestModules_EveryTemplateKeyClassified`, which per the pattern background fails on an unclassified key.
4. The start step holds starts once other runs plus own runs fill the cap: pinned by `TestStartReady_HubMaxRuns` rows TheHubsOtherRunsLeaveRoomForFewerStartsThanMaxRuns, TheDobbysOwnRunsCountTowardTheHubCap and AHubFullOfOtherRunsStartsNothing.
5. A hub cap of 0 starts nothing: pinned by the AHubMaxRunsOfZeroStartsNothing row.
6. An open front task starts past a full hub: pinned by the AnOpenFrontTaskStartsPastAFullHub row.
7. The hold log line, first held start of an episode: pinned by the `wantLog` assertion on the first row.
8. The resume log line, first start let through after a hold: **none**.
9. The hub read is lazy (once per tick, only when a start is about to go ahead), and a `HubSlots` read error fails the tick: **none**.
10. A nil `Deps.HubSlots` caps nothing beyond `beam.max_runs`: pinned indirectly. The existing `TestStartReady_*` rows run with a nil seam and would fail if a nil seam held starts.
11. `battencli.HubSlots` counts another dobby's run and leaves out the asking dobby's own run, a done entry, a gone entry and a run another machine owns. The prime's layer sets the cap. Pinned by the matching `TestHubSlots` rows.
12. `HubSlots` leaves out a pawl run without its landing hold (`runTakesNoSlot`): **none**. No row puts a beam project entry in a run status.
13. `battenRunsWhere`, refactored from `dobbyParentRuns`, keeps only runs whose parent the filter accepts: pinned by `TestHubSlots` TheAskingDobbysOwnRunIsLeftOut, and by the existing `DobbyRuns` callers' tests for the `==` filter.
14. `BuildView` sets `HubMaxRuns` and marks `AtHubMaxRuns` past the slots the hub leaves free: pinned by the `TestBuildView` row TheHubCapHoldsBackTheTasksPastTheSlotsTheHubLeavesFree.
15. `BuildView` with a nil Hub leaves `HubMaxRuns` nil and no `AtHubMaxRuns`: pinned by the existing `TestBuildView` rows, whose wants have nil `HubMaxRuns`.
16. `WaitingTask.Ready()` is false while `AtHubMaxRuns` is set: **none**. No row asserts `Ready()` on a task held only by the hub cap. The rendering that branches on it is human-read output, but `Ready()` is the structured contract in the view.
17. `DobbyViewReader.Read` carries the hub slots, or fails on a `HubSlots` error: **none**. Thin wiring.
18. The status header and wait reason in `DobbyLines` and `dobbyTaskWait`: exempt as human-read rendered output.
19. `readHubSettings` reads `beam.hub_max_runs` through the prime's stack and ignores a beam's own layer: pinned by `TestBeamModes`, where the hub layer says 6 and the beam says 1.
20. `readHubSettings` marks the hub cap unread when `beam.yaml` fails to load: **none**. `TestBeamModes_AFailedReadCostsItsOwnValue` asserts `Value: "8"` and breaks no prime-stack `beam.yaml`.
21. The board README hub line shows "Hub max runs": exempt as human-read rendered output.
22. `BoardSettingKeys` includes `hub_max_runs`, so a write to the key refreshes the board: **none**. No test of `touchesBoardSetting` or `refreshBoardAfterWrite` exists.

**Findings**

1. MEDIUM, design. `internal/dobbyengine/starts_test.go:82` (`TestStartReady_HubMaxRuns`).
   - Summary: the start step's lazy hub read has no row, nor does a failed `HubSlots` read, nor the "starts resume" log line.
   - Detail: deleting the `hub == nil` guard (a read per candidate), reading before readiness, or swallowing the error passes every row. So does dropping the resume line. The package doc (`internal/dobbyengine/doc.go:80-85`) and `startReady` doc (`starts.go:99-100`) state these behaviours.
   - Evidence: `starts.go:166-177` and `starts.go:336-337`; the test rows at `starts_test.go:90-128` set only `wantLog` on the hold line and never count seam calls or return an error.
2. LOW, design. `internal/battencli/hubslots_integration_test.go:136` (`TestHubSlots`).
   - Summary: no row covers the pawl-run exclusion, a beam project in a run status without its landing hold.
   - Evidence: `dobbyreads.go:162` calls `runTakesNoSlot(entry)`; the `entries` field at `hubslots_integration_test.go:152-168` holds only task entries.
3. LOW, design. `internal/dobbyengine/view.go:85`.
   - Summary: `WaitingTask.Ready()` now includes `!w.AtHubMaxRuns`, and no test would fail if that term were dropped.
   - Evidence: `view.go:85`; `TestBuildView` asserts struct equality but never calls `Ready()`, and the human-read `DobbyLines` is the only reader.
4. LOW, design. `internal/hubgeom/beammodes.go:251-256`.
   - Summary: the unread path for `beam.hub_max_runs` on the README hub line has no row.
   - Evidence: `beammodes_integration_test.go:173` asserts `MaxRuns: {Value: "8"}` because that test breaks no prime-stack `beam.yaml`.
5. LOW, design. `internal/hubgeom/beammodes.go:45`.
   - Summary: no test pins that a write to `beam.hub_max_runs` refreshes the board files. A grep finds no test of `touchesBoardSetting` or `refreshBoardAfterWrite`.
   - Evidence: `configcli.go:827-840` reads `BoardSettingKeys`; the grep in the tool call below returned nothing.

**Tool calls**

1. Grepped `*_test.go` for the resume line, for `HubSlots` seam uses outside the new test, and for `touchesBoardSetting` and `refreshBoardAfterWrite`. The manifest's greps had not targeted test files for these.
