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
`loom`'s template drops the `discussion:` block, and its in-module move table drops the flat `discussion_*` names, which D2's table maps instead.
`tapestry` is no longer a registered module.
Both new modules are per-worktree, as `tapestry` and `loom` are, and registered in `internal/configreg/configreg.go`.

Rationale: the operator's entry asks for exactly this split.
Keeping the `discussion` segment name inside `motif` keeps the segment helpers (`reviewbudget.SoftKey` and the perch names) and mirrors `jacquard.plan.*`.

### D2 — A cross-module move table, run first in every reconcile

A module's config spec gains a second move table: each entry names an old module and an old key in it, and the path in the owning module it moves to.
`jacquard`'s table moves every key of `tapestry` to the same path in `jacquard`.
`motif`'s table moves `loom.discussion` to `motif.discussion`, and each flat old name `loom.discussion_<leaf>` that `loom`'s move table maps today to the `motif.discussion` path it nests under.
`configsync` runs every module's cross-module table over a directory's files before any module's own move or prune pass in that reconcile,
so no prune of the old module's file, the forced prune of a local file and `lym config reconcile`'s `PruneUnknown` included, sees a key another module's table names.
Each move follows `yamlengine.MoveKeys`: a value and its comments move, a null old value is dropped, and an old value whose new path is already set is dropped, the new one winning.
That drops a value an older build writes to the old path after the move, once the new path holds one.
The table covers each layer the in-module table covers, in the same directory: the hub base file in the board dir, a worktree's tracked file and its local override file.
The reconciles are `hubreconcile.Ensure`'s walk on a binary change, a clone, `lym fabric reconcile` and `lym config reconcile`.
After the cross-module pass, the new module's own move table nests any flat `tapestry` name it carried, such as `jacquard.plan_max_bounces` to `jacquard.plan.max_bounces`.
A second reconcile over the result changes nothing.

Rationale: the in-module table cannot cross a module boundary (`configreg.MoveSettings` keeps each module's moves under its own top-level key), and modules reconcile in name order, so `loom`'s prune would run before a pass owned by `motif`.

### D3 — What is left of the old module's files

The cross-module pass removes a worktree's tracked `tapestry.yaml` and a local `tapestry.local.yaml` once it has emptied them; the worktree's file goes out in that worktree's reconcile commit.
It rewrites the hub base file `<board dir>/_lym/config/tapestry.yaml` to a header-only stub whose comment names `jacquard.yaml`.
Only the operator's `lym config reconcile --apply` removes that stub; no other reconcile does.
`loom.yaml` keeps every key but the moved `discussion:` block.

Rationale: in a hub the strict load's base layer for a per-worktree module is the hub base file, and a header-only file is a present base.
An older build still running loads `tapestry` from template defaults instead of failing on an absent base.
A worktree or local file is a sparse upper layer, and its absence fails no load of either build.
Bound: the stub holds no key, so a new build reads nothing from it and a repeated pass finds nothing to move.

### D4 — Board `run_settings` and `profiles.yaml` move by the same table

`configreg.MoveSettings` and `configreg.MoveRunSettings` apply the cross-module table inside each settings block:
`{tapestry: X}` becomes `{jacquard: X}`, and `{loom: {discussion: Y}}` becomes `{motif: {discussion: Y}}`, the new path winning where both are set.
`hubreconcile`'s walk carries it into every board entry's `run_settings` and mails the prime orch its one line of changes, as it does for an in-module move.
`profiles.yaml` and `profiles.template-base` move it in every `<profile>.<recipe>` block, through `configsync`'s block move.
Every read of a settings block moves old names in memory with the same table before it checks them:
`configreg.PrepareRunSettings` at a run's seed and the profiles check, so an entry or profile an older build wrote after the walk still starts its run.
The profiles template in `internal/runprofile/template.yaml` names the new modules.
`runprofile.ReinterpretJacquardBlocks` derives a profile's `jacquard` recipe block from its `tapestry` recipe block leaving out module `motif`, as it leaves out `loom.discussion` today, and still leaves out `loom.discussion` on a file the block move has not reached yet,
so the derived block holds no Discussion setting whichever of the reinterpretation and the block move runs first.

Rationale: the entry names both stores, and the walk already carries moves to `run_settings` and blocks.
`profiles.yaml` holds both old names in its `tapestry`, `motif` and `jacquard` recipe blocks today.

### D5 — Old names are refused on write, with the new name as the way forward

Every place a person or agent writes a key refuses an old name and names the new full key name, rendered by `configengine`'s key-name helper:
`lym config tapestry …` names module `jacquard`; `lym config loom` with a `discussion.<key>` names `motif.discussion.<key>`;
a `run_settings` write and a recipe row's setting reference (`configreg.CheckSettingKey`) holding `tapestry.<key>` or `loom.discussion.<key>` name the new key.
A load that meets an old path in a file layer, such as a `discussion:` block an older build wrote into `loom.yaml` after the walk, treats it as any key the template lacks does today:
the default and worktree layers warn once and load, naming `lym config reconcile --apply`; the local layer refuses, naming the same command.
That command moves the value per D2.

Bound: a load of a default or worktree layer, and a read of `run_settings` or `profiles.yaml` (D4), never refuses on an old cross-module name, so a value written by an older build halts no run.
A file-layer value stays ignored until a reconcile moves it: the operator's `lym config reconcile --apply`, the next binary change's walk, a clone or `lym fabric reconcile`; nothing else triggers one, and the warning names the command.

### D6 — Readers, recipes and prose follow the new names

Every Go reader of a `tapestry.*` key reads the `jacquard` module, and every reader of `loom.discussion.*` reads `motif`, by named key constants.
`contracts/recipes/jacquard-recipe.yaml` names `jacquard.*` setting references and `contracts/recipes/motif-recipe.yaml` names `motif.discussion.*`.
Every stencil, spec, doc, comment, template comment and PATTERN text that names a `tapestry.<key>` or `loom.discussion.<key>` config key names the new key; a mention of the recipe `tapestry` stays.
`loomengine`'s refusal of plan keys in `loom.yaml` names module `jacquard`.

Rationale: `PATTERN-config-key-names` requires every key name in full and current.

### D7 — `PATTERN-config-layers` names the cross-module move

The entry's overview line and its "Config reinterpretation" and "Keys the template lacks" rules say a move table may move a key across modules, run ahead of every module's own move and prune in the same reconciles,
and that a retired module's hub base file stays as a header-only stub until the operator's reconcile.

Rationale: the design adds a move mechanism that the entry's rule text, as written, limits to one module.

## Constraints

- `PATTERN-config-layers`: the move runs only in `configsync` and `hubreconcile`'s walk; `configengine` alone reads, stacks and forms layer paths, so the new table's file paths come from it.
- `PATTERN-config-layers`, "Keys the template lacks": no automatic removal of a key the running template lacks.
  D3 removes only files the move emptied and never a key it did not move; the hub stub waits for the operator.
- `PATTERN-config-key-names`: every new key name in messages, comments and docs is rendered in full from named constants.
- `PATTERN-tolerant-records`: board `run_settings` keep refusing no unknown key on read; only a write refuses an old name (D5).
- The new modules' hub base files: the walk calls `configsync.ReconcileHubWideAt` with `SeedDefaults` on, which seeds an absent per-worktree module's hub file, so `jacquard.yaml` and `motif.yaml` exist in the board dir before the cross-module pass fills them (read in `internal/configsync/configsync.go` by the lens review, 2026-12-02).
- Version skew this task leaves, which `config-version-skew` owns:
  an older build reads neither `jacquard.yaml` nor `motif.yaml`, so until it is replaced it runs `tapestry` and `loom.discussion` on template defaults, the hub's tuned values (today `plan.max_bounces: 2` and `discussion.reviewer_fan`) included.
  An older build also refuses a settings block naming module `jacquard` or `motif` (`configreg.PrepareRunSettings` refuses an unregistered module, `internal/configreg/runsettings.go`),
  so once the walk has moved `profiles.yaml` and `run_settings`, an older build's profiles check and run seed fail until it is replaced.
  D3's stub keeps an older build's load of the `tapestry` module from failing; nothing in this task keeps an older build's settings blocks readable.

## Auto-mode assumptions

- `motif` keeps the `discussion` segment (D1).
- The hub base file of `tapestry` stays as a stub until the operator's reconcile (D3).
- Default and worktree layers warn on a stray old path; reads of settings blocks move it in memory (D4, D5).
- `loom.raddle` stays in `loom` (Scope).

## Open risks

- `config-version-skew` (T7) changes the same config loading and `hubreconcile` walk, and owns the older-build failure on settings blocks named in Constraints.
  Whether this task's build waits for it, or the reverse, is the parent's ordering call when the Sketch is split.

## Acceptance criteria

- One broad `hubreconcile` walk test, tier1, on a hub fixture holding every old place at once:
  a hub base `tapestry.yaml` with a tuned key, a worktree `tapestry.yaml` with `implementer: weaver` and a flat `plan_max_bounces`,
  a `loom.local.yaml` with `discussion:` values, a hub `loom.yaml` with a `discussion:` value and a flat `discussion_max_bounces`,
  a board entry with `run_settings` `tapestry.implementer` and `loom.discussion.max_bounces`, and `profiles.yaml` recipe blocks holding both.
  After one walk, loads of `jacquard` and `motif` return every moved value, the `loom.local.yaml` values and the flat names included, and a value already set at the new path wins;
  the worktree and local `tapestry` files are gone, the hub `tapestry.yaml` is a header-only stub, `loom.yaml` keeps its other keys,
  `run_settings` and every profile block hold only new names, and no profile's `jacquard` recipe block holds a `motif` module; a second walk changes no file (D1, D2, D3, D4).
- The same fixture's `loom.local.yaml` `discussion:` values survive a `lym config reconcile --apply` run in place of the walk, moved to `motif` (D2, D5).
- One broad `configreg` test, tier0: `lym config tapestry`, a `loom` set of `discussion.<key>`, a `run_settings` write and a recipe setting reference holding an old name are each refused naming the new full key,
  while `PrepareRunSettings` over an entry holding `tapestry.implementer` returns the `jacquard` setting (D4, D5).
- A `configengine` case beside the walk test shows a worktree-layer `loom.yaml` holding a `discussion:` block loads with a warning naming `lym config reconcile --apply`, and a `loom.local.yaml` holding one is refused (D5).
- The loom recipe tests that build `jacquard` and `motif` rows resolve their settings from the `jacquard` and `motif` modules (D1, D6).
- Review: `lym config --help` lists `jacquard` and `motif` and no `tapestry`; recipe yamls, stencils, specs, docs and comments name no `tapestry.<key>` or `loom.discussion.<key>` config key (D6).
- Review: `pattern/PATTERN-config-layers.md` states the cross-module move, its place ahead of every prune, and the hub stub, and `PATTERN.md`'s line matches the PATTERN changes bullet (D7).

## PATTERN changes

- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, across modules too, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup up the project chain.

## Notes for the plan writer

- `runprofile.ReinterpretJacquardBlocks` is the nearest existing code that copies settings between blocks.
