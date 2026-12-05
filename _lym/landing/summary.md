# Rename the jacquard recipe to arras

The recipe that builds a task from its stored decision record is now `arras`, a shorter name to type.
The name was free: the retired arras recipe, which ran Discussion and the split perch, is gone from the repository.

## What changes

- **The rename.** The recipe name, its config module and keys (`arras.yaml`, `arras.implementer`, `arras.plan.*`, `arras.parts.*`, `arras.plan_ahead.*`), tapestry's `Arras` block row, the Go identifiers (`shedrun.RecipeArras`, `loomengine.ArrasModule`, `recipes.ArrasRecipe` and the rest), the files (`contracts/recipes/arras-recipe.yaml`, `internal/loomengine/arras.go`, `arras.yaml`, `arras_test.go`, `internal/loomcli/arrasrecord_integration_test.go`), the specs, stencils, orch role text, docs and both glossaries.
  The first commit is this rename alone; it changes no behaviour beyond the name.
- **Stored values carry over.** A hub that upgrades keeps working with what it stored under the old name:
  - The `arras` config module takes over the retired `jacquard` module the same way it took over `tapestry`:
    reconcile moves `jacquard.yaml` keys, in every layer, into `arras.yaml`;
    a run setting or recipe-row setting under `jacquard` is refused naming the `arras` key;
    and `lym config jacquard` is refused naming `arras`.
  - A seed (`shedrun.ParseSeed`), a board entry (`boardengine.Task.UnmarshalJSON`) or `board.default_recipe` holding `jacquard` reads as `arras`, through `shedrun.CurrentRecipeName`.
    A board entry is written back as `arras` at the board's next save.
  - A new profiles reinterpretation, `profiles-jacquard-renamed-arras`, runs last.
    It moves each profile's `jacquard` block and `defaults.jacquard` under `arras`.
    A moved block is laid over the `arras` block the template follow already wrote, so a value the hub tuned under `jacquard` wins and the template fills the rest.
    An entry written through an alias, a merge key or an anchor is flagged for a hand edit; Seed-Child then refuses the profile with the hand rename as its way forward, as it already did for tapestry's former name `loom`.
- **The retired-arras drop no longer drops the new recipe's entries.** `ReinterpretArrasDropped` (`profiles-arras-dropped`) dropped every `arras` block and `defaults.arras`.
  The reconcile's template follow runs before the reinterpretations, so on a hub that had not yet applied that drop it would have deleted the `arras` blocks the follow had just written.
  It now drops only a block holding a Discussion setting (module `motif` or `loom.discussion`) or a `loom.split` key, which no current arras block holds.
  It drops `defaults.arras` only when the profile it names is left with no `arras` block.

## Design decisions

- **Recorded IDs keep the old name.** The reinterpretation that derives each profile's arras block from its tapestry block keeps the ID `profiles-jacquard-blocks`, since hubs record it as applied under that ID; only its Go name changed, to `ArrasBlocksReinterpretationID`.
- **Read under both names, not migrated.** Seeds and board entries are read as `arras` at decode rather than rewritten in one pass; a board entry migrates at its next save.
  The alias is the one constant `formerRecipeArras` in `internal/shedrun`, for removal in a later release.
- **Not aliased:** the per-machine session-history cache, keyed by recipe, starts over for arras, since a fresh machine starts without it anyway.
  A raddle proposal written before the upgrade naming `jacquard` is refused by the proposal check, which names `arras`; no run was in flight at the rename.
- **Unchanged:** the research reports under `docs/research` keep `jacquard` as records of past runs.
  The Go identifiers that already said `Tapestry` (`TapestryConfig`, `LoadTapestryConfig` and the like) were left as they were, since the rename touched only the word jacquard.
- **Grammar.** The plain replace left "a arras"; those articles read "an arras" now. No other wording changed.
- **Registry order.** The `arras` module entry moved to its sorted place in `configreg.Modules`, and `RecipeArras` leads `shedrun.RecipeNames`.

## Tests

- New rows or tests: `TestReinterpretJacquardRenamed`; a retired-arras row in `TestReinterpretArrasDropped` that drops a Discussion block and keeps a current one with its default; `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop` now upgrades a hub that carried the jacquard blocks but never dropped the retired arras ones, through the follow and its pending reinterpretations; a `jacquard.yaml` row in `TestReconcileAll_MovesAcrossModules`; the `jacquard` module name in `TestOldNamesRefusedOnWrite`; a former-name seed in `TestParseSeed`; a former-name default in `TestLoadConfig_DefaultRecipe`; and `TestLoad_ReadsTheArrasRecipesFormerNameAsArras` for a stored board entry.
- `go vet` passes on every changed package.
  The test suite was not run before this description was written.

## Merge danger

**Door:** one-way
**Blast radius:** config
