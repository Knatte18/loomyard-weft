# Two autonomy levels, a module verdict, and the carry of hubs at off

## What changes

`beam.autonomy` takes `halts` or `full`; the level `off` is gone and `halts` is the template default.
A level that does not read, or a refused value, answers each row's `halts` cell and reads no cell override.
`stopclass.ReadStampedLevel` reads a stored `off` or `false` stamp as `halts`, and the strip of a line's level stamp still takes `off`.

### The settlement table

The action rows keep two level columns and three verdicts: `operator`, `orch` and `module`.
`module` (`stopclass.VerdictModule`) means the autonomy module takes the step and mails the orch what needs its judgement.
`lym` stays only as `stopclass.Settle`'s verdict for a run's stops.

- One row, `note-to-task` (`stopclass.ActionNoteToTask`), replaces `task-from-note`, `darn-from-triage`, `darn-from-note`, `motif-from-note`
  and the three `triage-agent-*` rows.
  The triage agent starts, writes and releases where that row answers `module`, asked under the note's own cell overrides.
- `intake` and `tidy-remove-note` read `operator` / `module`; `tidy-remove-note`'s enforcement is now `code`.
- The rows `discussion`, `raddle-proposal`, `drift-judge` and `orch-wake` go.
  `motif.discussion.interactive`, `loom.raddle.auto_approve`, `drift.judge_ask_parent`, `drift.judge_interactive`
  and `beam.orch_wake_batched` now decide at every level by themselves.
  At `loom.raddle.auto_approve: false` the run's parent approves.
  `drift.judge_ask_parent` defaults to `true`, and a judge's ask that ends unanswered halts the run at every level.
- `stopclass.AllowedOverrides` allows `operator` and `orch` on an `operator` or `orch` cell, and `operator` alone on a `module` cell.
  The `halts` cells of `note-to-task`, `release-draft`, `intake` and `tidy-remove-note` take no `orch`.
  `feature-note`, `profile-or-project`, `set-autonomy`, `end-review` and `vet-issue` stay closed.

Table before, as `lym beam autonomy` rendered it (action texts shortened to the row ids):

| Row | off | halts | full | Enforcement |
| --- | --- | --- | --- | --- |
| `cancel` | operator | operator | orch, reports | orch-role |
| `darn-from-triage` | operator | operator | lym | role-triage |
| `darn-from-note` | operator | operator | lym | role-triage |
| `release-draft` | operator | operator | orch, reports | board-policy |
| `queue-move` | operator | orch, reports | orch, reports | orch-role |
| `discussion` | setting | lym | lym | code |
| `raddle-proposal` | setting | orch | orch | orch-role |
| `motif-from-note` | operator | operator | lym | role-triage |
| `task-from-note` | operator | operator | orch, reports | role-triage |
| `feature-note` | operator | operator | operator | board-policy |
| `research-note` | operator | operator | orch, reports | board-policy |
| `note-remove-merge` | operator | operator | orch, reports | board-policy |
| `project-or-wide` | operator | operator | orch, reports | orch-role |
| `profile-or-project` | operator | operator | operator | orch-role |
| `profile-triage-keys` | operator | operator | orch, reports | orch-role |
| `set-autonomy` | operator | operator | operator | orch-role |
| `set-triage-keys` | operator | operator | orch, reports | orch-role |
| `set-other-key` | operator | orch | orch | orch-role |
| `set-capacity` | operator | orch, reports | orch, reports | orch-role |
| `set-hub-wide-key` | operator | operator | orch, reports | orch-role |
| `heddle-rule` | operator | operator | orch, reports | orch-role |
| `end-review` | operator | operator | operator | role-beams |
| `adopt` | operator | operator | orch, reports | orch-role |
| `other-hub` | operator | operator | orch, reports | orch-role |
| `orch-choice` | operator | operator | orch, reports | orch-role |
| `intake` | none | none | lym | code |
| `intake-by-orch` | operator | operator | orch, reports | role-intake |
| `vet-issue` | operator | operator | operator | role-intake |
| `drift-judge` | setting | lym | lym | code |
| `orch-wake` | orch | orch | setting | code |
| `triage-agent-start` | none | none | lym | code |
| `triage-agent-darn` | none | none | lym | code |
| `triage-agent-skip` | none | none | lym | code |
| `tidy-remove-note` | operator | operator | lym | board-policy |

Table after, rendered the same way:

| Row | halts | full | Enforcement |
| --- | --- | --- | --- |
| `cancel` | operator | orch, reports | orch-role |
| `note-to-task` | operator | module | code |
| `release-draft` | operator | orch, reports | board-policy |
| `queue-move` | orch, reports | orch, reports | orch-role |
| `feature-note` | operator | operator | board-policy |
| `research-note` | operator | orch, reports | board-policy |
| `note-remove-merge` | operator | orch, reports | board-policy |
| `tidy-remove-note` | operator | module | code |
| `project-or-wide` | operator | orch, reports | orch-role |
| `profile-or-project` | operator | operator | orch-role |
| `profile-triage-keys` | operator | orch, reports | orch-role |
| `set-autonomy` | operator | operator | orch-role |
| `set-triage-keys` | operator | orch, reports | orch-role |
| `set-other-key` | orch | orch | orch-role |
| `set-capacity` | orch, reports | orch, reports | orch-role |
| `set-hub-wide-key` | operator | orch, reports | orch-role |
| `heddle-rule` | operator | orch, reports | orch-role |
| `end-review` | operator | operator | role-beams |
| `adopt` | operator | orch, reports | orch-role |
| `other-hub` | operator | orch, reports | orch-role |
| `orch-choice` | operator | orch, reports | orch-role |
| `intake` | operator | module | code |
| `intake-by-orch` | operator | orch, reports | role-intake |
| `vet-issue` | operator | operator | role-intake |

The full rendering, action texts included, is in `docs/overview.md` between its table markers.

### Code that acts on the table

- `internal/dobbyengine`: triage lines are drawn per level and per whether the module takes the notes;
  intake and the board-tidy removal ask their rows for `module` under new `Cells` seams of `IntakeDeps` and `TriageDeps`, which `internal/beamcli` wires.
  The batched report reads no level: `ReportDeps.Level` goes.
- `internal/loomengine`, `internal/driftengine`, `internal/loomcli`: `ApplyAutonomy`, `AutonomyForcedSetting`,
  the setting lookup's autonomy wrapper and the drift config's `Autonomous` field go.
  `RaddleModeAt` answers auto or parent from `loom.raddle.auto_approve` alone.
- `internal/autonomyengine`, `internal/boardengine`, `internal/hubgeom`: `module` replaces `lym` where they read the table;
  a failed level read answers `halts`.
- The status bar's autonomy buttons and the hub view's toggle offer `halts` and `full` only.
- `TestAutonomyLevels_ComparedOnlyInStopclass` drops `off` from the levels it matches.

### Carrying hubs across

- `beam-autonomy-two-levels` (beam) rewrites `beam.autonomy: off` to `halts` in the hub file and folds `beam.autonomy_cells`:
  a cell of a folded row moves to `note-to-task` at its level, the strictest verdict winning (`operator` over `orch` over `module`);
  a cell of a removed row, of the level `off`, or with a verdict its cell no longer allows, goes.
  The same fold runs on each walked worktree's tracked beam.yaml on every walk, beside the value renames.
  `off` and `false` both rename to `halts` in tracked files, run_settings and profiles, and the check refuses a layer holding `off` with the rename's way forward.
- The carry of `off`, `false` and `true` into local beam.yaml files now runs on every walk with no marker; the prime's local file is flagged, not rewritten.
- An explicit `drift.judge_ask_parent: false` is dropped once from the hub drift.yaml, from profile blocks,
  from entries' run_settings and from each machine's local layers, so a `false` set afterwards stays.
  `configreg.Reinterpretation` gains `CarryEntrySettings` and `CarryLocal` for the last two.
- Each layer that sets `motif.discussion.interactive`, `loom.raddle.auto_approve` or `drift.judge_interactive` to `true` is flagged.
- The walk's reinterpretation notice names every change, the widening of `queue-move`, `set-other-key` and `set-capacity`
  for a hub carried from `off` or setting no level, the changes a hub at `halts` gets with no key set,
  the arbiter's accept of a deferred round at `full`, the hold on an operator-only step,
  the dropped `operator` or `held` cells of run-stop rows under the heading of steps the orch now takes,
  and each dropped `orch` override on a closed `halts` cell.

### Docs and pattern

`PATTERN-autonomy-table` and its background say who takes a step, the operator, the orch or the module, and that an unread level answers the `halts` cell.
The orch's role files, the board-policy skill, the glossaries, the triage spec and the overview drop the removed rows and the level `off`.
At `full` the orch bundles, promotes or skips a note `note-to-task` covers only on a mail of the autonomy module.

## Design decisions

- The per-worktree carry of a tracked `drift.yaml`, with a tracked marker that fabric writes into a new worktree's records, is left out.
  `drift` is a hub-wide module: `configengine.LayerFile` gives a hub-wide module no worktree layer in a hub,
  and `configreg` says its file is never read or written in a worktree's config directory, so no such file exists to carry.
  `internal/fabricengine` and `internal/fabriclayout` are therefore unchanged.
- The reconcile test that walks a hub across the move extends the existing `TestEnsure_StaleWalk` in `internal/hubreconcile`,
  since the walk, its markers and its notice live there; the reinterpretations' own rows are tier0 tests in their packages.
  It has no mid-merge worktree case, which only a tracked drift.yaml would need.
- Each module registers its own reinterpretation, so the hub-wide walk mails their lines in its one reinterpretation notice;
  the per-machine local-layer carries keep their own notices.
- The notice names the hold on an operator-only step and its Slack post, not a user note, which no code here writes.
- A cell override with a verdict a cell lost (`orch` on `release-draft@halts` or `note-to-task`) is skipped by the lookup and the config check, as a removed row's is, since a hub may still hold one.
- The entries' run_settings carry of `judge_ask_parent: false` runs once, after the walk that commits its marker; a failed save is logged with its way forward and not retried.

## To check by hand

- The four tmux recordings under `internal/testkit/tmuxrec/testdata` were edited by hand, not re-recorded:
  their `status-format` call drops the `off` autonomy button and its condition, as `internal/reedengine/bar.go` now renders it.
  `TestRecordings_RealTmux` re-records them against a real tmux.
- `contracts/orchrole/role-triage.md` and `internal/heddleengine/board-policy.md` gained the rule that, where `note-to-task` reads `module`, the orch acts on a note only on the module's mail.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy
