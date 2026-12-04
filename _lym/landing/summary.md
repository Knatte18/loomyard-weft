# Autonomy levels off/halts/full from one table; per-beam triage cadence

`beam.autonomy` now takes `off`, `halts` and `full`.
`off` is the old `false`, `halts` is the old `true`, and `full` keeps its name.
`halts` names what the middle level hands the orch, so it no longer reads as full autonomy.

Every decision that depends on the level now comes from one Go table in `internal/stopclass`, beside the stop class rows.
Each action row gives a verdict per level: `orch`, `operator`, `held`, `lym`, `setting` or `none`.
Go sites that branched on the level ask the table instead, and the orch's role text and `docs/overview.md` show the same rendered table.
Triage cadence becomes four per-task settings, and every dobby triages the notes under its own beam.

Closes: none, no issue is linked.

## What changes

- **Level names.**
  Declared once in `internal/stopclass`; `beamsetting`, `dobbyengine` and `orchengine` take them from there, and `orchengine`'s int-typed level is gone.
  The status bar toggle steps `off`, `halts`, `full` and writes those values; bar words are `autonomy-off`, `autonomy-halts`, `autonomy-full`.
  The beam template default is `off`.
- **Migration.**
  A `configreg.Reinterpretation` on the beam module and one on the profiles module rewrite `false` to `off` and `true` to `halts`.
  `hubreconcile`'s walk applies them in the hub base file, every worktree's `beam.yaml` and every stored `run_settings`.
  A once-per-machine carry rewrites the untracked local `beam.yaml` files.
  Each step matches YAML and JSON booleans as well as text.
  The hub-wide rewrite mails the prime orch once, and the local carry mails it once per machine.
  After the migration a layer admits only the new names, and a refused old value names the new one.
  A value stamped before the rename, in a halt notice, a dobby state record or a run's status history, reads through one alias reader in `internal/stopclass`:
  `false` as `off`, `true` as `halts`, `unattended` as `full`.
- **Level branches ask the table.**
  This covers `arbiterstop`, `shedarbiter`, `loomcli`, the Bouncer bound in `shedadapters`, `sheddriver`, the severe posts and intake gate in `dobbyengine`, `orchcli`, `hubgeom`, `slackcli`, `battencli`, and the drift and pawl wiring.
  Each action row also names the level it reads when the level does not read: its most restrictive column.
  That is `full` for the accept row whose `full` cell is `held`, and `off` for every other row.
  A refusal names the table's verdict and its way forward.
- **Rendering.**
  `orchengine.RenderRoleFile` renders the table into `contracts/orchrole/role-autonomy.md` at a placeholder line.
  `docs/overview.md` carries the same table between markers, and a test compares that block with the renderer's output.
  The role file drops the per-level statements the table now makes and keeps one severe-class list naming its rows.
- **Triage cadence.**
  `beamsetting.TaskKeys` gains `beam.triage_cadence` (`immediate`, `batch`, `off`; template `batch`), `beam.triage_types` (template `bug`), `beam.triage_batch_min` (template 60) and `beam.triage_batch_count` (template 10).
  They are read through `dobbyengine`'s per-task lookup, and the settings view shows each place's cadence and types.
  `beam.triage_wait_h` stays worktree-wide.
- **Triage per dobby.**
  Every dobby lists the covered notes whose `parent_beam` is its own worktree and posts only to its own orch.
  The post fails while that orch is not live, and the notes stay fresh for a later tick.
  Each dobby keeps its own triage memory.
  A tick that sends lines sends one per level among the listed notes, each stamped with its level.
  Where the table lets the orch make the task, the line asks it to bundle and release.
  Where the operator decides, the line asks the orch to propose bundles.
- **Role text.**
  The triage how-to moves into the new `contracts/orchrole/role-triage.md`, which `orch-role.md` tells the orch to read on any `[dobby triage]` line.
  The glossary gains `halts`, `settlement table` and `triage cadence`.
  `PATTERN-autonomy-table` records the rule that only the table decides what a level allows.

## Behaviour changes to know about

- A hub below `full` now receives triage lines asking for proposals; `beam.triage_cadence` `off` stops them.
- At `full` the orch makes and releases a motif task from a note that needs a Discussion, and promotes the resulting Sketch to its raddle run, without asking.
  Projects and profile `wide` stay the operator's at every level.
- At `halts` the orch keeps run-level calls: `lym loom decision add` and answering an agent's design question, as `true` allowed.
  The operator keeps the design that makes or shapes tasks from notes.
- Moving a task in the start queue stays the operator's at every level.
- The orch may set every per-worktree key and `run_settings` key except `beam.autonomy` and the four triage keys, and may not reach them through a profile or project.
  The role text holds the orch to this; no Go refusal enforces it.
- Each dobby starts with no triage memory, so its first triage holds every covered note under its beam, including ones the prime's dobby listed earlier.
  The same holds for a state record written before this change.

## Design decisions

- A note is held, not listed, when it was filed across a gap past `triageGapBound`, at a dobby's first triage, or when it was not covered at the last recorded tick.
  This keeps a hub flooded with old notes from sending them all at once.
- A line goes when an `immediate` note is fresh, a `batch` note has waited `beam.triage_batch_min`, the fresh count reaches the smallest nonzero `beam.triage_batch_count`, an intake conclusion owes a line, or a listed note passes `beam.triage_wait_h` on a probe tick.
  Triage adds no wait loop; `immediate` is bounded by the dobby's tick.
- A machine on an older build refuses `off` and `halts` in a hub file once a newer machine's walk writes them, as it refused `full` before.
  `configengine.RefusalOfNewerBuild` marks that as build skew.

## To check by hand

- `hubreconcile`: `TestEnsure_StaleWalk` in `internal/hubreconcile/ensure_integration_test.go` asserts that every tracked path of the board checkout except `board.json` is clean after the walk, because the walk rewrites `run_settings` in `board.json` and leaves that file to the board's own sync.
  Beside it, `assertConfigDirClean` still checks the config directory.
  Check that the `board.json` exclusion hides no change the walk should not make.
- `dobbyengine`: at a dobby's first triage, `internal/dobbyengine/triage.go` clears the seen and due-listed entries of every note whose chain read at that tick, so each is held and listed afresh.
  An entry for a note whose chain did not read stays, since that note changes no set.
  Check that this keeps no stale entry from an older build's record that should be cleared.
- Run a hub through a real walk with `true`/`false` in a local `beam.yaml`, a worktree `beam.yaml`, a stored `run_settings` and a run profile, and confirm `halts` and `off` result and a second walk changes nothing.
- Watch one beam under `immediate` and one under `batch` for the line timing and the per-level lines.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy
