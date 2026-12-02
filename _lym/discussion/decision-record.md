# Decision record — recipe-config-by-recipe

## Goal

Config follows the recipes.
The `tapestry` config module becomes the `jacquard` module, its keys unchanged under the new module name.
The `discussion:` block of the `loom` module becomes the `motif` module, as `motif.discussion.<key>`.
Tapestry gets no config module of its own: a tapestry run reads `motif.*` for its Discussion rows and `jacquard.*` for the rows after them.

Every place that holds an old name today reaches the new name with no operator step and no lost value:
the hub base files in `_bolt`, every worktree's tracked file, every local override file, board `run_settings` and `profiles.yaml`.

## Scope

In:

- A `jacquard` module and a `motif` module, both per-worktree, replacing the `tapestry` module and `loom.discussion`.
- A cross-module move table, applied at the head of every reconcile that applies the in-module move table.
- The old module's files after the move: emptied ones removed, the hub base file left as a header-only stub.
- Board `run_settings` and `profiles.yaml` blocks renamed by the same table, and moved in memory where they are read.
- Refusals of the old names on write, each naming the new name.
- Recipe setting references, Go key names, stencils, specs, docs and PATTERN text renamed.

Out:

- `loom.raddle`, `loom.review`, `loom.code`, `loom.split` and the other `loom` keys: they stay in `loom`.
  Raddle is its own recipe with its own profile block, and `review` and `code` serve several recipes.
- Profile recipe block names (`tapestry`, `motif`, `jacquard`, …) in `profiles.yaml`: unchanged; only the module names inside a block move.
- The machine layer: no key of `tapestry` or `loom.discussion` is classified `CategoryMachine`, so neither module has a machine file to move.
- Version skew in general, which `config-version-skew` owns; this task states the skew it leaves (Constraints).

## Decisions

### D1 — Two modules replace `tapestry` and `loom.discussion`

`jacquard` takes the `tapestry` module's template, `OpenMaps`, `CheckValues`, `CheckLoad`, categories and in-module move table, with every key path unchanged (`jacquard.plan.max_bounces`, `jacquard.implementer`, `jacquard.plan_ahead.*`, `jacquard.parts.*`).
Its template moves from `internal/loomengine/tapestry.yaml` to `internal/loomengine/jacquard.yaml` (new).
`motif` is a new module whose template, `internal/loomengine/motif.yaml` (new), holds the `discussion:` block exactly as `loom`'s template holds it today, so `loom.discussion.reviewer_fan` becomes `motif.discussion.reviewer_fan`.
Its categories and value checks come with it.
`loom`'s template drops the `discussion:` block.
Its in-module move table drops the bare `discussion` entry, which `motif`'s cross-module table maps instead (D2),
and the flat `discussion_*` names, which `motif`'s in-module move table takes over.
`tapestry` is no longer a registered module.
Both new modules are per-worktree, as `tapestry` and `loom` are, and registered in `internal/configreg/configreg.go`.

Rationale: the operator's entry asks for exactly this split.
Keeping the `discussion` segment name inside `motif` keeps the segment helpers (`reviewbudget.SoftKey` and the perch names) and mirrors `jacquard.plan.*`.

### D2 — A cross-module move table, run first in every reconcile

A module's config spec gains a second move table: each entry names an old module and an old key in it, and the path in the owning module it moves to.
`jacquard`'s table moves every key of `tapestry` to the same path in `jacquard`.
`motif`'s table moves the `loom.discussion` block to `motif.discussion`, a scalar `loom.discussion` to `motif.discussion.model`,
and each flat old name `loom.discussion_<leaf>` that `loom`'s move table maps today to the same flat name in `motif`.

The pass runs at the head of every call of `configsync.ReconcileAll` and `configsync.ReconcileHubWideAt`,
over a directory's files before any module's own move, seed or prune pass in that call,
so no prune of the old module's file, the forced prune of a local file and `lym config reconcile`'s `PruneUnknown` included, sees a key another module's table names.
That reaches every reconcile: `hubreconcile.Ensure`'s walk on a binary change and its single-pair reconcile, a clone, `lym fabric reconcile`,
and `lym config reconcile` with and without `--layer default`.
The table covers each layer the in-module table covers, in the same directory: the hub base file in the board dir, a worktree's tracked file and its local override file.

The pass moves leaf by leaf.
An area entry, `tapestry` whole or `loom.discussion`, is first expanded to the leaves the old file holds under it,
and each old leaf moves to the same leaf path in the new module.
A scalar `loom.discussion` is a leaf of its own, judged at `motif.discussion.model`.
Each move follows `yamlengine.MoveKeys` over the expanded leaf table, never over the area entry, since `MoveKeys` judges a whole entry (`internal/yamlengine/move.go:93-99`):
a value and its comments move, a null old leaf is dropped, and an old leaf whose new leaf path is already set is dropped, the new one winning.
An old leaf the new module lacks moves even when the new area holds other leaves.
That drops a value an older build writes to an old path after the move only once the same new leaf path holds one.

When the new module's file at that layer is absent and the pass has a value to move, the pass creates it at the same layer:
the hub base file in the board dir as the header-only base (`configengine.SparseBaseHeader`) holding the moved units,
the worktree's tracked file, or the local override file.
This holds at every site that runs the pass,
a clone and `lym fabric reconcile` included, which call `ReconcileHubWideAt` without `SeedDefaults` (`internal/fabriccli/clone.go:73`, `internal/fabriccli/fabric.go:705`).

After the cross-module pass, the new module's own move table nests any flat or scalar name the pass carried.
`jacquard`'s table, `tapestry`'s today, nests `jacquard.plan_max_bounces` to `jacquard.plan.max_bounces` and a scalar `jacquard.plan` to `jacquard.plan.model`.
`motif`'s in-module table, holding the flat `discussion_*` names `loom`'s table drops, nests `motif.discussion_max_bounces` to `motif.discussion.max_bounces`.
Every flat name keeps its flat name through the cross-module pass and is nested only by the new module's own table,
so a file holding both a scalar `discussion: opus` and a flat `discussion_max_bounces` moves both.

The pass reports each file it creates, rewrites or removes, and each line it moved, in the reconcile's results,
though `tapestry` is no longer a registered module.
The walk builds its hub commit and each worktree's reconcile commit from those results (`internal/hubreconcile/walk.go:267-276`, `394-404`),
so both commits, and the moved-keys notice, carry the pass's files and lines.
A second reconcile over the result changes nothing.

Rationale: the in-module table cannot cross a module boundary (`configreg.MoveSettings` keeps each module's moves under its own top-level key), and modules reconcile in name order, so `loom`'s prune would run before a pass owned by `motif`.

### D3 — What is left of the old module's files

The cross-module pass removes a worktree's tracked `tapestry.yaml` and a local `tapestry.local.yaml` once it has emptied them; the worktree's file goes out in that worktree's reconcile commit.
It rewrites the hub base file `<board dir>/_lym/config/tapestry.yaml` to a header-only stub whose comment names `jacquard.yaml`,
only once its values are written to the hub `jacquard.yaml`.
A `loom` file the pass empties becomes the header-only base (`configengine.SparseBaseHeader`) when it is the hub base file or, in a checkout with no board dir, the worktree file the strict load takes as its base;
an emptied worktree `loom.yaml` over a hub base, or an emptied `loom.local.yaml`, is removed.
A `loom` file the pass does not empty keeps every key but the moved `discussion:` block.

Only the operator's `lym config reconcile --layer default --apply`, run from the hub's prime worktree, removes the hub `tapestry.yaml` stub; no other reconcile does.
The change makes that path, `reconcileDefaultLayer` in `internal/configcli/hubwide.go`, remove it:
`ReconcileHubWideAt` today writes a file the prune empties as the header-only base and never deletes it.

Every file the pass creates, rewrites or removes, at the worktree, local and hub base layers, joins the walk's snapshot and restore (`snapshotConfig` and `restoreConfig` in `internal/hubreconcile/walk.go`).
A walk that fails after the pass then leaves each old file as it was and removes each new one.
`tapestry.local.yaml` needs this most: the snapshot today covers local files of registered modules only.
`lym config reconcile --layer default --apply` restores through `snapshotBoardConfig` in `internal/configcli/hubwide.go`, which covers every file of the board's config dir and so every hub base file the pass touches.

Rationale: in a hub the strict load's base layer for a per-worktree module is the hub base file, and a header-only file is a present base.
An older build still running loads `tapestry` from template defaults instead of failing on an absent base.
A worktree or local file is a sparse upper layer, and its absence fails no load of either build.
Bound: the stub holds no key, so a new build reads nothing from it and a repeated pass finds nothing to move.

### D4 — Board `run_settings` and `profiles.yaml` move by the same table

`configreg.MoveSettings` and `configreg.MoveRunSettings` apply the cross-module table inside each settings block:
`{tapestry: X}` becomes `{jacquard: X}`, and `{loom: {discussion: Y}}` becomes `{motif: {discussion: Y}}`, leaf by leaf as D2 moves files, the new leaf path winning where both are set.
As in files, the cross-module table runs over a block before any module's own move table,
so a flat `loom.discussion_max_bounces` reaches `motif.discussion_max_bounces` first and `motif`'s own table then nests it.
`hubreconcile`'s walk carries it into every board entry's `run_settings` and mails the prime orch its one line of changes, as it does for an in-module move.
`profiles.yaml` and `profiles.template-base` move it in every `<profile>.<recipe>` block, through `configsync`'s block move.

Every read of a settings block moves old names in memory with `configreg.MoveRunSettings` before it checks them, and writes nothing back.
The reads are the profiles check, `checkProfiles` in `internal/configreg/runsettings.go`, which is the profiles module's `CheckLoad`,
and a run's seed, `configreg.PrepareRunSettings` and `configreg.LayerRunSettings` as `internal/battencli/runsettings.go` calls them, reached from `internal/battenshed/seamchild.go`.
An entry or profile an older build wrote after the walk still starts its run.
`PrepareRunSettings` itself moves nothing and refuses an old cross-module name (D5),
so the board's `run_settings` write, `validateRunSettings` in `internal/boardcli/runsettings.go`, refuses it.
`checkProfiles` also serves as the write check of a `lym config profiles` set (`setChecked` in `internal/configcli/configcli.go`),
so that set refuses an old cross-module name in a profile block before it runs the module's `CheckLoad`, naming the new full key.
The profiles template in `internal/runprofile/template.yaml` names the new modules.
`runprofile.ReinterpretJacquardBlocks` derives a profile's `jacquard` recipe block from its `tapestry` recipe block leaving out module `motif`, as it leaves out `loom.discussion` today, and still leaves out `loom.discussion` on a file the block move has not reached yet,
so the derived block holds no Discussion setting whichever of the reinterpretation and the block move runs first.

Rationale: the entry names both stores, and the walk already carries moves to `run_settings` and blocks.
`profiles.yaml` holds both old names in its `tapestry`, `motif` and `jacquard` recipe blocks today.

### D5 — Old names are refused on write, with the new name as the way forward

Every place a person or agent writes a key refuses an old name and names the new full key name, rendered by `configengine`'s key-name helper:
`lym config tapestry …` names module `jacquard`; `lym config loom` with a `discussion.<key>` names `motif.discussion.<key>`;
a `run_settings` write, refused by `configreg.PrepareRunSettings` (D4), a `lym config profiles` set (D4), and a recipe row's setting reference (`configreg.CheckSettingKey`) holding `tapestry.<key>` or `loom.discussion.<key>` name the new key.
A load that meets an old path in a file layer, such as a `discussion:` block an older build wrote into `loom.yaml` after the walk, treats it as any key the template lacks does today.
The default layer warns once and loads, naming `lym config reconcile --layer default --apply` from the hub's prime worktree.
The worktree layer warns once and loads, naming `lym config reconcile --apply` in that worktree.
The local layer refuses, naming `lym config reconcile --apply`.
Each command moves the value per D2.

Bound: a load of a default or worktree layer, and a read of `run_settings` or `profiles.yaml` (D4), never refuses on an old cross-module name, so a value written by an older build halts no run.
A file-layer value stays ignored until a reconcile moves it.
Every call of `configsync.ReconcileAll` and `configsync.ReconcileHubWideAt` runs the pass at its head (D2), and nothing else moves the value.
Those calls serve `lym config reconcile --apply` for the worktree and local layers, `lym config reconcile --layer default --apply` for the default layer,
the next binary change's walk, the single-pair reconcile, a clone and `lym fabric reconcile`;
the warning names the command for its layer.

### D6 — Readers, recipes and prose follow the new names

Every Go reader of a `tapestry.*` key reads the `jacquard` module, and every reader of `loom.discussion.*` reads `motif`, by named key constants.
`contracts/recipes/jacquard-recipe.yaml` names `jacquard.*` setting references and `contracts/recipes/motif-recipe.yaml` names `motif.discussion.*`.
Every stencil, spec, doc, comment, template comment and PATTERN text that names a `tapestry.<key>` or `loom.discussion.<key>` config key names the new key; a mention of the recipe `tapestry` stays.
`loomengine`'s refusal of plan keys in `loom.yaml` names module `jacquard`.

Rationale: `PATTERN-config-key-names` requires every key name in full and current.

### D7 — `PATTERN-config-layers` names the cross-module move

The entry's overview line and its "Config reinterpretation" and "Keys the template lacks" rules say a move table may move a key across modules, run ahead of every module's own move and prune in the same reconciles,
and that a retired module's hub base file stays as a header-only stub until the operator's `lym config reconcile --layer default --apply`.
Its Layers rule says a reconcile moves a key that any module's move table names, across modules too, where it says the module's move table today.
Its Local files section adds to the listed removals a reconcile's removal of a local file that a move emptied.

Rationale: the design adds a move mechanism that the entry's rule text, as written, limits to one module.

### Added after Discussion (parent, 2026-12-02): Land config-version-skew first

Decision: The build of this task lands only after config-version-skew (T7) has landed: option (a) of F7. Raddle's build part, or this task's build, depends on config-version-skew, so a build that tolerates unknown modules in settings blocks is deployed before the walk moves profiles.yaml and run_settings.

Rationale: The operator chose on 2026-12-02 to run this as a motif with its build chained after config-version-skew, which changes the same config loading; options (b) and (c) break older running builds or widen scope.

### Added after Discussion (parent, 2026-12-02): F4: editor saves refuse a moved-away key too

Decision: D5 reaches editor saves: a card adds a check after the save in configcli's worktree editor path and in copyStagedToHub (internal/configcli/hubwide.go). It refuses a saved key that configengine.MovedAwayName answers, names the new full key and restores the file. The load itself keeps warning, as D5's bound requires.

Rationale: D5 says every place a person or agent writes a key refuses an old name; an editor save that writes a value lym then silently ignores is the failure D5 exists to prevent, and the check is one card.

## Constraints

- `PATTERN-config-layers`: the file move runs only in `configsync` and `hubreconcile`'s walk,
  and `configreg`'s settings-block reads apply the same table in memory without writing (D4);
  `configengine` alone reads, stacks and forms layer paths, so the new table's file paths come from it.
- `PATTERN-config-layers`, "Keys the template lacks": no automatic removal of a key the running template lacks.
  D3 removes only files the move emptied and never a key it did not move; the hub stub waits for the operator.
- `PATTERN-config-key-names`: every new key name in messages, comments and docs is rendered in full from named constants.
- `PATTERN-tolerant-records`: board `run_settings` keep refusing no unknown key on read; only a write refuses an old name (D5).
- The new modules' hub base files: the walk calls `configsync.ReconcileHubWideAt` with `SeedDefaults` on,
  and the seed of an absent per-worktree module's hub file runs inside that module's own turn (`internal/configsync/configsync.go:515-530`), after the cross-module pass.
  The pass creates `jacquard.yaml` or `motif.yaml` when it has a value to move (D2), and the seed then finds that file present.
  A clone and `lym fabric reconcile` seed no per-worktree module's hub file,
  so for `jacquard` and `motif` the file the pass creates is the only hub file they write.
- Version skew this task leaves, which `config-version-skew` owns:
  an older build reads neither `jacquard.yaml` nor `motif.yaml`, so until it is replaced it runs `tapestry` and `loom.discussion` on template defaults, the hub's tuned values (today `plan.max_bounces: 2` and `discussion.reviewer_fan`) included.
  An older build also refuses a settings block naming module `jacquard` or `motif` (`configreg.PrepareRunSettings` refuses an unregistered module, `internal/configreg/runsettings.go`),
  so once the walk has moved `profiles.yaml` and `run_settings`, an older build's profiles check and run seed fail until it is replaced.
  D3's stub keeps an older build's load of the `tapestry` module from failing; nothing in this task keeps an older build's settings blocks readable.

## Auto-mode assumptions

- `motif` keeps the `discussion` segment (D1).
- The hub base file of `tapestry` stays as a stub until the operator runs `lym config reconcile --layer default --apply` from the hub's prime worktree (D3).
- Default and worktree layers warn on a stray old path; reads of settings blocks move it in memory (D4, D5).
- `loom.raddle` stays in `loom` (Scope).

## Open risks

- `config-version-skew` (T7) changes the same config loading and `hubreconcile` walk, and owns the older-build failure on settings blocks named in Constraints.
  Whether this task's build waits for it, or the reverse, is the parent's ordering call when the Sketch is split.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - empty-old-area-refused-on-read (class design, severity MEDIUM, open in rounds 1)
  - loosened-rows-no-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- One broad `hubreconcile` walk test, tier1, on a hub fixture holding every old place at once:
  - a hub base `tapestry.yaml` with a tuned key, and a worktree `tapestry.yaml` with `implementer: weaver` and a flat `plan_max_bounces`;
  - a hub `loom.yaml` holding only a `discussion:` block, as this hub's does, with `reviewer_fan` and `max_bounces` set,
    beside a hub `motif.yaml` already holding a different `discussion.reviewer_fan`;
  - a worktree `loom.yaml` holding a scalar `discussion: opus`, a flat `discussion_max_bounces` and another `loom` key;
  - a `loom.local.yaml` with `discussion:` values;
  - a board entry with `run_settings` `tapestry.implementer` and `loom.discussion.max_bounces`, and `profiles.yaml` recipe blocks holding both.

  After one walk, loads of `jacquard` and `motif` return every moved value, the `loom.local.yaml` values and the flat names included.
  The hub `motif.discussion.reviewer_fan` keeps its own value, and the hub `motif.discussion.max_bounces` holds the moved one.
  The worktree's `motif.discussion.model` is `opus`.
  The worktree and local `tapestry` files are gone, the hub `tapestry.yaml` is a header-only stub, and the hub `loom.yaml` is the header-only base.
  The worktree `loom.yaml` keeps its other key.
  `run_settings` and every profile block hold only new names, and no profile's `jacquard` recipe block holds a `motif` module; a second walk changes no file (D1, D2, D3, D4).
- The same fixture's `loom.local.yaml` `discussion:` values survive a `lym config reconcile --apply` run in place of the walk, moved to `motif` (D2, D5).
- A tier0 row of `configsync`'s `ReconcileHubWideAt` tests, called with `SeedDefaults` off as a clone and `lym fabric reconcile` call it,
  on a board dir holding a tuned `tapestry.yaml` and no `jacquard.yaml`:
  after it `jacquard.yaml` holds the value as a sparse base, a load of `jacquard` returns it, and `tapestry.yaml` is the header-only stub (D2, D3).
- One broad `configreg` test, tier0: `lym config tapestry`, a `loom` set of `discussion.<key>`, a `lym config profiles` set, a recipe setting reference,
  and `PrepareRunSettings` over an entry holding `tapestry.implementer`, as the board's `run_settings` write calls it,
  are each refused naming the new full key.
  The profiles check, `checkProfiles`, passes a profile holding `tapestry.implementer` (D4, D5).
- A tier0 row of `battencli`'s `TestPrepareRunSettings` in `internal/battencli/runsettings_test.go`:
  a run's seed over an entry holding `tapestry.implementer`, with and without a profile, returns the `jacquard` setting (D4).
- Tier0 rows of `loomengine`'s `TestLoadConfig_Loads` and `TestLoadConfig_Refuses` in `internal/loomengine/config_test.go`,
  each given a board-dir `loom.yaml` base and, for the warning, log capture where the test lacks either:
  a worktree-layer `loom.yaml` holding a `discussion:` block loads with a warning naming `lym config reconcile --apply`, and a `loom.local.yaml` holding one is refused (D5).
- The tier0 recipe table tests of `internal/loomengine` that build Discussion, plan and parts rows (`TestDiscussionTable`, `TestPlanTable`, `TestPartsTable`, `TestPartsPlanTable`),
  and `TestLoadTapestryConfig`, resolve their settings from the `jacquard` and `motif` modules (D1, D6).
- Review: `lym config --help` lists `jacquard` and `motif` and no `tapestry`; recipe yamls, stencils, specs, docs and comments name no `tapestry.<key>` or `loom.discussion.<key>` config key (D6).
- Review: `pattern/PATTERN-config-layers.md` states the cross-module move, its place ahead of every prune, and the hub stub (D7).
  Its Layers rule names a move across modules, and its Local files section lists the removal of a local file a move emptied.
  `PATTERN.md`'s line matches the PATTERN changes bullet.

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, across modules too, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup up the project chain.

## Notes for the plan writer

- `runprofile.ReinterpretJacquardBlocks` is the nearest existing code that copies settings between blocks.
