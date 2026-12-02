# Config modules motif and jacquard replace tapestry and loom.discussion

Config now follows the recipes.
The `tapestry` config module becomes `jacquard`, with every key path unchanged (`jacquard.plan.max_bounces`, `jacquard.implementer`, `jacquard.plan_ahead.*`, `jacquard.parts.*`).
The `discussion:` block of the `loom` module becomes the new `motif` module, as `motif.discussion.<key>`.
Tapestry has no config module of its own: a tapestry run reads `motif.*` for its Discussion rows and `jacquard.*` for the rows after them.
Both modules are per-worktree and registered in `internal/configreg/configreg.go`.
`loom.raddle`, `loom.review`, `loom.code`, `loom.split` and the other `loom` keys stay in `loom`.

Every place that holds an old name reaches the new name with no operator step and no lost value:
the hub base files in the board dir, each worktree's tracked file, each local override file, board `run_settings` and `profiles.yaml`.

## What changes

- `internal/loomengine`: `tapestry.go` and `tapestry.yaml` become `jacquard.go` and `jacquard.yaml`.
  `motif.go` and `motif.yaml` are new and hold the `discussion:` block exactly as `loom`'s template held it, with its categories and value checks.
  `loom`'s template and in-module move table drop the `discussion` block and the flat `discussion_*` names; `motif`'s in-module table takes the flat names over.
  Every Go reader of a `tapestry.*` or `loom.discussion.*` key reads the new module through named key constants.
- `internal/configengine` and `internal/yamlengine`: a module's config spec gains a second move table, `CrossMoves`, whose entry names an old module and key and the path it takes in the owning module.
  `yamlengine` gains area-aware move helpers that expand an old area to the leaves the file holds and move each leaf.
- `internal/configsync`: `crossmove.go` runs the cross-module pass at the head of every `ReconcileAll` and `ReconcileHubWideAt` call, ahead of any module's own move, seed or prune.
  That covers the hub walk, its single-pair reconcile, a clone, `lym fabric reconcile` and `lym config reconcile` with and without `--layer default`.
  The pass works at each layer in the same directory: the hub base file, a worktree's tracked file and a local override file.
- `internal/configreg` and `internal/battencli`: `MoveSettings` and `MoveRunSettings` apply the same table inside board `run_settings` and `profiles.yaml` blocks.
  Every read of a settings block moves old names in memory and writes nothing back.
- `internal/configcli`, `internal/boardcli` and `internal/runprofile`: writes refuse old names (see below).
  `runprofile.ReinterpretJacquardBlocks` leaves module `motif` out of the `jacquard` block it derives from a `tapestry` recipe block.
- Recipe setting references in `contracts/recipes`, stencils, specs, docs, comments, the profiles template and `pattern/PATTERN-config-layers.md` name the new keys.
  `PATTERN-config-layers` now states the cross-module move, its place ahead of every prune, the retired module's hub stub, and the removal of a local file a move emptied.

## Design decisions

- **The move is leaf by leaf.**
  An old area, `tapestry` whole or `loom.discussion`, is expanded to the leaves the old file holds, and each leaf moves to the same leaf path in the new module.
  A value and its comments move; a null old leaf is dropped; an old leaf whose new path is already set is dropped, the new one winning.
  A scalar `loom.discussion` is a leaf of its own, moved to `motif.discussion.model`.
  Flat names such as `discussion_max_bounces` and `plan_max_bounces` keep their flat names through the cross-module pass and are nested by the new module's own move table, so a file holding both a scalar and a flat name moves both.
- **The pass creates the new module's file when it has a value to move.**
  The hub base file starts as the header-only base (`configengine.SparseBaseHeader`).
  This matters because a clone and `lym fabric reconcile` call `ReconcileHubWideAt` without `SeedDefaults`, so the pass is the only writer of `jacquard.yaml` and `motif.yaml` there.
- **What stays of the old files.**
  A worktree's `tapestry.yaml` and a `tapestry.local.yaml` the pass empties are removed; the worktree's file goes out in that worktree's reconcile commit.
  The hub `tapestry.yaml` becomes a header-only stub naming `jacquard.yaml`, so an older build's strict load still finds a base.
  Only `lym config reconcile --layer default --apply` from the hub's prime worktree removes the stub (`reconcileDefaultLayer` in `internal/configcli/hubwide.go`).
  A `loom` file the pass empties becomes the header-only base when it is the hub base file or a standalone checkout's worktree file; an emptied worktree `loom.yaml` over a hub base, or an emptied `loom.local.yaml`, is removed.
  A `loom` file the pass does not empty keeps every key but the moved block.
- **The walk's commits and restore cover the pass.**
  Every file the pass creates, rewrites or removes appears in the reconcile results, so the hub commit, each worktree's reconcile commit and the moved-keys notice carry it.
  The walk's snapshot and restore in `internal/hubreconcile/walk.go` include those files, so a walk that fails after the pass leaves each old file as it was and removes each new one.
- **Old names are refused on write, never on read.**
  `lym config tapestry`, a `lym config loom` set of `discussion.<key>`, a `lym config profiles` set, a recipe row's setting reference, a board `run_settings` write and an editor save each refuse an old name and name the new full key.
  A file-layer load that meets an old path warns once at the default and worktree layers, naming the reconcile command for that layer, and refuses at the local layer.
  A read of `run_settings` or `profiles.yaml` never refuses an old name, so a value an older build wrote after the walk still starts its run.
  An empty old area or an empty retired module in a settings block is read without refusal as well.
- **Config version skew is left to a separate change.**
  An older build reads neither `jacquard.yaml` nor `motif.yaml`, so it runs `tapestry` and `loom.discussion` on template defaults, the hub's tuned values included.
  It also refuses a settings block naming module `jacquard` or `motif`, so once the walk has moved `profiles.yaml` and `run_settings`, its profiles check and run seed fail until it is replaced.
  This change is meant to land after the change that makes builds tolerate unknown modules in settings blocks.
- **Two existing test rows were loosened from refusal to pass**, because old names now move in memory on every settings read: `TestProfilesCheckLoad` in `internal/configreg` and `TestPrepareRunSettings` in `internal/battencli`.
  The refusal on write stays pinned by `TestDispatchSet`.
  Each row's commit message records why it was loosened.

## To check by hand

- Run one real `lym config reconcile --layer default --apply` from the hub's prime worktree on a hub that still holds a tuned `tapestry.yaml`, and confirm the stub goes and `jacquard.yaml` holds the tuned value.
- Confirm `lym config --help` lists `jacquard` and `motif` and no `tapestry`.
- Check that `internal/configreg/runsettings.go` reads an empty old area (`loom: {discussion: {}}`) or an empty retired module (`tapestry: {}`) in a settings block without refusal on every read path, and refuses only on write.
- Check that the two loosened test rows named above are the only assertions widened, and that each has its reason in its commit message.

## Merge danger

**Door:** one-way
**Blast radius:** config

The hub walk on the first run of the new binary rewrites config files, board `run_settings` and `profiles.yaml` and commits the result, so a revert does not undo it.
The same pass runs in every `lym config reconcile`, clone and `lym fabric reconcile`.
A hub with a tuned `tapestry` or `loom.discussion` value is affected, and so is any older build still running against it: it loses the tuned values and fails its settings checks until replaced.
A failed walk restores the files it touched.
