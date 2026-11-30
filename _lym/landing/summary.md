# Rename beam.autonomy's unattended level to full

`beam.autonomy` takes `false`, `true` or `full`.
`full` is the level that was called `unattended`: the orch settles every halt, never asks the operator, and only a severe halt reaches them.
Only the name changes; every rule the level carries is the same.

## What changes

- **Config value.** `beamsetting.AutonomyFull = "full"` replaces `AutonomyUnattended`.
  Every checking path, the load, the local values check and the per-task lookup, takes `false`, `true` or `full`,
  and now refuses `unattended` the way it refuses any other unknown text.
  The beam template's comment names `full`.
- **Code names.** `dobbyengine.AutonomyFull`, `stopclass.LevelFull` and `orchengine.AutonomyFull` replace the `Unattended` constants.
  The bouncer seam on `shedrecipe`'s env and on `shedadapters.BouncerConfig` is now `FullAutonomy func() bool`, where it was `Unattended`.
  The circling refusals in `internal/loomcli/circling.go` now say the run's `beam.autonomy` "is full or does not read".
  The orch's prompt line reads "Autonomy is full: …", and the board files show the level as `full`.
- **Texts.** The orch role and its autonomy file, whose section is now `## Full autonomy`,
  the arbiter and bouncer stencils, the shed recipe spec and the overview all name `full`.
- **Glossary.** The autonomy line admits "auto" and drops "full auto" from its never-list.
  The level's line is renamed **full autonomy**: it admits "full auto" and "auto full", and rules out "unattended mode".
- Every "unattended" that means plainly "with no operator present", such as "an unattended run" in comments, is kept.

## Carrying a hub across the rename

A hub file still holding `autonomy: unattended` would stop loading under the new binary, so the change ships a migration:

- `dobbyengine.ReinterpretAutonomyFull`, registered as reinterpretation `beam-autonomy-full` on the beam module,
  rewrites `unattended` to `full` in the hub's `beam.yaml`, keeping comments and other keys.
  It flags each told worktree's own or local `beam.yaml` that still sets `unattended`, with `lym config beam --set autonomy=full` as the way forward.
- `dobbyengine.ReinterpretProfileAutonomyFull`, registered as `profiles-autonomy-full` on the run-profiles module,
  renames the value in each profile block's beam settings.
  It shares a new `renameProfileValues` helper with the existing pull-request profile rename.
- `RenameRunSettingsModes` becomes `RenameRunSettingsValues` and renames a board entry's `run_settings` value of either key.
  The hub walk runs it on every walk, so an entry seeded later never carries the old value.
- `flagRetiredValues` now reads only the keys its replacement map names.
  The existing reinterpretations pass maps over the same keys they read before, so their flags are unchanged.

## Design decisions

- The rename ships as its own reinterpretations with new IDs.
  It does not widen the existing `beam-pull-request-modes` map, whose board marker is already set on running hubs and would never run again.
- The per-worktree carry of board settings, `CarryBeamTaskSettings`, is left alone.
  It carries only `beam.pull_request` and `beam.land_notice` once per machine, and a worktree file holding `unattended` is flagged instead.
- Dated research documents under `docs/research/` keep the old name, since they record the design as it stood when written.
- The hub's own nickname instructions, which read "auto full" as the `unattended` level, live outside this repository and are not edited here.

## Tests

- `TestReinterpretAutonomyFull` pins the hub-file rewrite, comments kept, boolean levels untouched,
  and the flag for a worktree's own and local file.
- `TestReinterpretProfileRenamedValues` covers both profile renames, each leaving the other key's values alone.
- `TestCarryMovedRunSettings_RenamedBeamValuesAreRewritten` gains a row for `autonomy: unattended` in a board entry's `run_settings`.
- `TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels` takes `full` and now refuses `unattended`.
- Every other test that named the level now names `full`.

## Merge danger

**Door:** one-way
**Blast radius:** config
