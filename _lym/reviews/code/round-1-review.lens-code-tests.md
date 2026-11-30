```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that would fail if it broke.

**Behaviour → pinning test**

1. `checkTaskSetting`, the load and the local values check take `full` and refuse `unattended`: `TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels`, rows "full reads full", "a quoted full reads full" and "the renamed unattended is refused". The refusal text asserts `[false true full]` (internal/dobbyengine/config_test.go:142-158).
2. `ReinterpretAutonomyFull` rewrites the hub file, keeps comments and leaves boolean levels untouched: `TestReinterpretAutonomyFull`, rows 1 and 2 (reinterpret_test.go:409-419).
3. `ReinterpretAutonomyFull` flags `unattended` in a worktree's own file or local file: `TestReinterpretAutonomyFull`, rows 3 and 4 (reinterpret_test.go:421-439).
4. `ReinterpretAutonomyFull` does not flag current autonomy values or a renamed `pull_request`. This pins the new `mapped` skip in `flagRetiredValues` for the autonomy caller: `TestReinterpretAutonomyFull`, row 5 (reinterpret_test.go:442-446).
5. `flagRetiredValues` output for the existing callers: `TestReinterpretPerTaskSettings` and `TestReinterpretPullRequestModes` (reinterpret_test.go:22, 230). The added `AutonomyKey` iteration is unobservable for those callers, because a nil inner map never matches. Pinned enough.
6. `ReinterpretProfileAutonomyFull` and the shared `renameProfileValues`: `TestReinterpretProfileRenamedValues`, both renames, each leaving the other key alone (reinterpret_test.go:503-540).
7. `RenameRunSettingsValues` renames autonomy in board `run_settings`, and the result passes `PrepareRunSettings`: `TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten`, row `autonomy_unattended` (hubreconcile/carry_test.go:100-143).
8. `RenameRunSettingsValues` with both a renamed `pull_request` and `unattended` in one entry, and the order of its returned lines: **none** (finding F1).
9. Registration, order and `RunsWithoutFile` of `beam-autonomy-full` and `profiles-autonomy-full`: configreg_test.go:43 and :95. No walk test, which matches the earlier reinterpretations; the generic walk machinery is unchanged.
10. `stopclass.Settle` at `LevelFull`, and the recorded string: the verdict grids and `TestLevelAndVerdict_HoldTheirRecordedStrings` (stopclass_test.go).
11. `orchAutonomy` mapping: `TestOrchAutonomy_KeepsEachLevel` (orchcli/start_test.go:1709).
12. The orch launch line for full autonomy: `TestWithLaunchFacts`, `FullUnderSlack` and `FullUnderTerminal` (orchengine/prompt_test.go:45, 48).
13. The board shows `full`: `TestBeamModes` (hubgeom/beammodes_integration_test.go:110).
14. `hubgeom.Autonomy` reads `full`: `TestAutonomy` (hubgeom/autonomy_integration_test.go:83).
15. The Bouncer's `FullAutonomy` seam: `TestBouncer_AutoAccept`, three rows (shedadapters/bouncer_escalation_test.go:505-512). It is wired to the env in envkit and the wiring test; `TestWire_DefaultConfig` covers fail-closed (loomcli/wiring_test.go:247).
16. Circling accept refused under `full`, its way forward, and the Finalize refusal: `TestCirclingVerb_Refusals`, the full-autonomy rows. Fail-closed on an unread level: `TestCirclingCLI_PreRunResolvesTarget`.
17. Arbiter prompt carries `full`: `TestPrompt` (shedarbiter/prompt_test.go:82).
18. Notice stamp carries `full`: `TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy` (beamcli, row `PrimeDobbyFull`).
19. `config set autonomy=full` is accepted: `TestDispatchSet` (configcli_test.go:541-547).
20. Pawl and slack autonomy seams read `full` as on: `TestPawlDeps_AutonomousReadsFullAsOn` and `TestWireProduction_OrchAutonomousReadsFullAsOn`.
21. Template comment, glossary, orch role, stencils, spec and overview: static prose, exempt.

**Findings**

- **F1.** LOW, design. Location: internal/dobbyengine/reinterpret.go:219-237 (`RenameRunSettingsValues`). No row has an entry that holds both a renamed `pull_request` value and `autonomy: unattended`. So the new loop over both rename sets is not pinned: that both get renamed in one pass, and that the lines come back in order, `pull_request` first. Each row of `TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten` sets one key only (internal/hubreconcile/carry_test.go:100-104, 108). Fix: add a row whose `run_settings` hold both `pull_request: merge` and `autonomy: unattended`, and assert both values and the two lines in order.

**Tool calls**

1. A grep of reinterpret_test.go's test functions and worktree rows, plus a search for walk-level tests of the new IDs. My context lacked the test rows outside the diff hunks, which I needed to judge the coverage of the `flagRetiredValues` callers and of the walk.
