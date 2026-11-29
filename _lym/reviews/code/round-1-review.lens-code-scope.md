```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** These are the goal points under `## Goal`. The record has no `Added after Discussion` entries.

- G1: number a queued task only when nothing holds it, in start order.
- G2: mark a waiting task with what holds it (`after &lt;slug&gt;`) and keep its release place out of sight.
- G3: a `## Settings` table replaces the `Hub-wide default` line. It has one row for the root and each open beam, with autonomy, PR setting, the window mode in force and `beam.max_runs`.
- G4: under the table, once: `gate.slots`, `board.default_recipe` and the default run profiles.
- G5: name the machine the values were read on.
- G6: a failed read costs its own cell, not the whole section.
- G7: README section mode lines keep only parent branch and beam PR; project files add window mode and `max_runs`.
- G8: re-render the board after a `lym config` write that touches a shown key, in any layer; a failed render only warns.

**Changes → decision**

- C1 `render.go` (`startPlaces`, `startPlacesOf`, `unmetHandles`, `queueCell`, `queueAfterPrefix`) → G1, G2.
- C2 `boardengine/doc.go` queue paragraph → forced by C1.
- C3 `boardengine/beammodes.go`:
  - type changes: `Machine`, `Hub`, `HubSettings`, `WindowPlacement`, `MaxRuns`, `Unread`, `MachineSubject`; the `HubWide` field removed;
  - functions `settingsSection`, `hubSettingsLine`, `settingCells`, `openBeams`, `machineText`;
  - the unread texts.
  
  These trace to G3, G4, G5 and G6.
- C4 `modeLines(project, withSettings)` and its two call sites in `render.go` → G7.
- C5 `hubgeom/beammodes.go`:
  - `readRootMode`, `readBeamSettings` (window placement), `readMaxRuns` → G3;
  - `readHubSettings` → G4;
  - `readMachineName` → G5;
  - unread marking instead of errors → G6;
  - `NamedWorktree` moved earlier in `readBeamMode` → forced by `readMaxRuns`.
- C6 new named constants: `dobbyengine.MaxRunsKey`, `desktophook.WindowPlacementKey` (exported), `gateslot.SlotsKey`, `boardengine.DefaultRecipeKey`, each with the in-file replacements of its literal → forced by `BoardSettingKeys` (C7) and PATTERN-code-conventions.
- C7 `configcli` (`refreshBoardAfterWrite`, `writtenKeys`, `touchesBoardSetting`, `afterWrite` in `configDirs`/`menu`) and `hubgeom.BoardSettingKeys` → G8.
- C8 `docs/overview.md`, `configcli/doc.go`, `hubgeom/doc.go` → forced by C1, C3 and C7.
- C9 test edits: `TestBeamModes`, `TestRenderToDisk_ReadsTheInstalledBeamModes`, new `TestConfigWriteRerendersTheBoard` → forced by C3, C5 and C7.
- C10 commit `b4f856ba6`, comment line breaks → forced by the comment lint on the traced changes.

No change traces to nothing: the diff adds no unrequested scope.

**Decision → changes**

- G1: C1, partly built (F1).
- G2: C1.
- G3: C3, C5.
- G4: C3, C5.
- G5: C3, C5.
- G6: C3, C5, partly built (F2).
- G7: C4, partly built (F3).
- G8: C7, partly built (F4).

**Findings**

- **F1 — MEDIUM, scope.** `internal/boardengine/render.go` `startPlacesOf`/`queueCell` (diff 002, lines 643–657 and 733–743). G1 asks for a number only on a task "nothing holds". The diff counts only unmet dependencies as holds. A released task held by an adopt hold or owned by another machine still gets a start number. The hold is `owners.HoldOf` and the owner is `OwnedElsewhere`, which dobby reads from the board's owners (`internal/battencli/dobbyreads.go` `DobbyTasks`/`readTaskPlacement`), and the render already loads the owners (`readmeOwners`). A pause holds the task too, and dobby skips such a task (`internal/dobbyengine/starts.go` `startReady`; `view.go` `WaitingTask.Ready`). The narrowing appears only as a writer's design decision in `_lym/landing/summary.md` ("Holds the board cannot see … do not take a task's number away"). No record entry covers it.
- **F2 — MEDIUM, scope.** `internal/hubgeom/beammodes.go` `readBeamMode` (diff 007, lines 127–148). G6 is only partly built. A beam whose worktree is on this machine still loses its whole Settings row in four cases: `TaskSettingChain` fails, `NamedWorktree` fails, or the origin or landing record read fails. `BeamModes` leaves such a beam out with a warning. The renderer then shows `not read on this machine` in every cell (`settingCells`, diff 002, lines 237–241). Those are four settings that did read, labelled with a wrong reason. The origin and landing facts are not even Settings cells.
- **F3 — LOW, scope.** `internal/boardengine/render.go` `projectSectionContent` calls `modeLines(project, false)` (diff 002, line 690). G7 says "project files add window mode and `max_runs`". A beam's section nested in another project's file, such as a beam under a plain project in that project's file, gets the short README-style line without the settings. Only the beam's own file header carries them. The summary declares this choice ("Nested project sections inside a project file use the short mode line"), but the entry does not license it.
- **F4 — LOW, scope.** `internal/configcli/configcli.go` `runReconcile` and `hubwide.go` `reconcileDefaultLayer` are untouched, and only `runConfig`/`runMenu` call `refreshBoardAfterWrite` (diff 003, lines 112–115 and 172). G8 asks for a re-render after any `lym config` write that touches a shown key. `lym config reconcile --apply`, including `--layer default`, writes config files. It can move a shown key through a move table or drop a null one (`configcli/doc.go` lines 74–85), and nothing re-renders the board after it. The doc added at `configcli/doc.go` (diff 003, lines 184–188) lists the re-rendering paths and leaves reconcile out without saying so.

Tool calls:
1. `ls`/`grep` of `docs/research/bolt-readme-settings-study.md`: the entry names it as the source of the study and sample, and my context did not hold it.
