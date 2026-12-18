```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the amended board entry's Goal points and to the record's `Added after Discussion` entries.

**Decisions (Goal points and added entries) and the changes that build them**

- **Goal title and D1 (two levels, `halts` the default, an unread level answers `halts`, no override when the level does not read).** Built by:
  - `stopclass`: `LevelOff` removed, `Levels`, `shipped`, `Decide` unread → `halts`, `ReadStampedLevel`.
  - `beamsetting` and `dobbyengine` level constants.
  - The `dobbyengine` template default `halts`.
  - `checkTaskSetting` refuses `off` via `renamedAutonomyOff`.
  - `hubgeom` failed read → `halts`.
  - `beamcli` refusal and fallback lines, `dobbyintake`/`dobbytriage` defaults.
  - `tasksetting` `LookupAutonomy`.
- **D2 settings bullets** (`orch-wake`, `discussion`, `raddle-proposal` and `drift-judge` rows go; four keys and `beam.orch_wake_batched` decide at every level; `judge_ask_parent` defaults to `true`; an unanswered ask halts; template comment corrected). Built by:
  - `stopclass` rows removed.
  - `reportflush.go` `deliversBatched`, and `ReportDeps.Level` gone in `nudge`, `piecer`, `triageagent` and `beamcli` `dobbydeps`/`dobbyevents`.
  - `loomengine` `ApplyAutonomy`, `AutonomyForcedSetting` and `RaddleModeAt` removed or rewritten.
  - `driftengine` `Autonomous`, `ApplyAutonomy` and `verify.go` (`askToRepeat`, `runJudgeSession`, `haltOnEndedAsk`).
  - `loomcli` `autonomy.go` deleted, `driftwiring`, `raddlewiring`, `wiring`.
  - Template comments in loom, motif, drift and beam.
  - Forced edits: `raddleverbs` help text, `raddle-recipe.yaml`, `raddle-template-agent.md`, the `docs/overview.md` raddle line.
- **D4 (new table, verdicts `operator`/`orch`/`module`, `note-to-task` row, `AllowedOverrides`, intake/triage/tidy act on `module`, orch takes a note step only on a mail).** Built by:
  - `stopclass` `actions.go`, `cells.go`, `stopclass.go`, `doc.go`.
  - `dobbyengine` `triage.go` (`moduleTakes`, `triageGroups`, `sweepTakes`), `triageagent.go` (`triageAgentWired`, writes no longer gated per row), `intake.go` and `tidy.go` (`moduleActs` with `Cells`), and the `config.go` helpers.
  - `beamcli` `autonomyCellsReader` wiring.
  - `autonomyengine` `item.go` (`VerdictModule` → orch frame), `boardengine` `intakeText`.
  - `role-triage.md`, `board-policy.md`, `orch-role.md` (`note-to-task`), `beam-triage-spec.md`.
- **D10 (carry).** Built by:
  - `dobbyengine` `autonomyfold.go` (`ReinterpretAutonomyTwoLevels` and its profile form, `planCellFold`, `foldWorktreeCells`, notice lines).
  - `reinterpret.go` (`renamedAutonomyOff`, `CarryAutonomyLevels`, `RenameWorktreeValues` fold, `retiredMeaning` widening).
  - `autonomycells.go` (`retiredAutonomyCell`, `removedAutonomyLevels`, `narrowedAutonomyCells`).
  - `driftengine` `askparentcarry.go` (hub file, profiles, run_settings, local-layer carry).
  - `loomengine` `reinterpret.go` flags.
  - `configreg` `CarryEntrySettings`/`CarryLocal` and its registrations.
  - `hubreconcile` `applyReinterpretations` entry carries, `carryMovedRunSettings` carries, `carryAutonomyLevels` with no marker, `carryLocalLayers`.
  - `autonomyengine` `stripStamp` (still takes `off`).
  - **Not built:** the per-worktree tracked drift.yaml carry and its tracked marker (see finding 1).
- **D11 renderers, toggles and scan; role files and board-policy use `note-to-task`.** Built by:
  - `stopclass` `RenderActions` and the overview table.
  - `beamcli` `autonomytable`/`autonomytoggle`, `reedengine` `bar.go`, `reedcli` `barpush.go`, the viewcli test.
  - `levelscan_enforcement_test.go`.
  - `docs/hub-view.md`, `docs/design/gui/spec.md`, `orch-role.md`, `role-triage.md`, `board-policy.md`.
- **Glossary lines lose `off`.** Built by `glossary.md` and `glossary-core.md`.
- **Exports: `VerdictModule` and the `note-to-task` action.** Built in `stopclass`. **The tracked marker's name in `internal/fabriclayout`, written by `internal/fabricengine`: not built** (finding 1).
- **Added entry F25 (D8 stands; module promotes and releases through the triage agent).** Built by the `triageagent.go` release write gated by `triageReleases`, with draft offers kept in `autonomyengine`.
- **Added entry "Operator-only steps at full reach the operator".** No change in this diff builds the hold, Slack post or user note. It is D3 work, which this part's Delivers does not list, so I raise no scope finding for it beyond D10's notice wording (finding 2).
- **Added entry F13.** A record-only clarification that asks for no code change; none made.

**Changes that only follow from a traced change**

- `cmd/lym/filelength_test.go`: the ratchet is lowered to the shrunken lengths of `dobbydeps.go`, `verify.go` and `wiring.go` (commit `6c5065b2d`).
- `PATTERN.md` rewording of the `PATTERN-cli-cobra` and `PATTERN-bolt-squash` overview lines. The overview headroom gate (`internal/pattern/headroom.go`) forced a cut once the declared `PATTERN-autonomy-table` text grew (commits `21ee4202e`, `d27ecfa65`). The meaning is unchanged.
- `internal/testkit/tmuxrec/testdata/*.json`: the status-format argv follows the `reedengine` `bar.go` change.
- Test fixtures that moved from `off` to `halts`/`full` across `beamcli`, `hubgeom`, `orchcli`, `loomcli`, `boardengine`, `reedengine`, `viewcli`, `autonomyengine` and `dobbyengine`.
- `configreg` tests, `hubreconcile` `carry_test`, `reinterpret_test` and `ensure_integration_test`.

**Changes that trace to no decision:** none found.

**Findings**

1. **MEDIUM, decision.** Location: `internal/driftengine/askparentcarry.go`, together with the missing `internal/fabricengine` and `internal/fabriclayout` changes. D10's per-worktree carry of a tracked drift.yaml is not built. That carry drops the key once, commits a tracked marker in the worktree's records, keeps a later `false`, carries a mid-merge worktree on a later walk, and has a forked pair inherit the marker; new worktrees are made with the marker in their records. The Goal's Exports also promise the marker name in `fabriclayout`, written by `fabricengine`. The change description (`_lym/landing/summary.md`, Design decisions, first bullet) leaves this out on the writer's own judgement: drift is hub-wide, and `configengine.LayerFile` (`internal/configengine/layers.go:195`) gives a hub-wide module no worktree layer in a hub. That reasoning matches the code, but no ruling records the omission, and the amended entry still asks for it ("D10 whole, the drift carry with its markers"). Fix: leave the code as it is and defer to the run's parent, who rules whether the per-worktree drift carry and the `fabriclayout` export are void because drift is hub-wide. Evidence: decision-record.md D10 drift bullet and the Goal Exports line; `layers.go:195`.

2. **LOW, decision.** Location: `internal/dobbyengine/autonomyfold.go`, `operatorStepLine`. D10 says the notice names "the hold and the user note on an operator-only step, which both levels get (D3)". The notice line says the step "reaches the operator on Slack" and names no user note. The change description admits this ("not a user note, which no code here writes"); no code in the tree writes a user note for such a step (`internal/boardengine/userstep.go` defines only the type). Fix: defer to the parent, who decides whether the notice names the user note now or the part that builds D3 amends the notice. Evidence: `autonomyfold.go` `operatorStepLine`; decision-record.md D10 notice bullets and the added entry "Operator-only steps at full reach the operator".

Tool calls: none. Everything I needed was already in my context.
