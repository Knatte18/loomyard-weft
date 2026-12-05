# Remove the retired arras recipe and the machinery only it reached

The `arras` recipe was retired and no longer offered, but the code still armed, named and read it.
This change removes it from the repository, along with every path only it reached, so the name is free for the `jacquard` rename.
Research reports under `docs/research` are untouched, since they record past runs.

## What changes

- **Recipe and names.**
  `contracts/recipes/arras-recipe.yaml`, its embedding in `contracts/recipes`, `shedrun.RecipeArras`, the `lym shed` arming row,
  and the `loomrecipe` registration are gone.
  `shedrun.OfferedRecipeNames` existed only to hide arras, so it is gone too, and the unknown-recipe errors list `RecipeNames()`.
  The board store's offered-recipe check (`checkOfferedRecipe`) is dropped with it.
- **Split perch.**
  The `loom.split.*` keys, `loomengine.PerchSplit` and `SplitConfig`, the Raddle-Review segment's rows,
  and the `loom-rubric-raddle-review` stencil are removed.
  `stopclass.ActionSplitApproval` and its row in the orch texts are removed.
- **Raddle perch mode.**
  `RaddleModePerch`, `loomrecipe.HoldsSplitPerch`, the `SplitPerch` seam of the raddle write,
  the perch flag and perch-outcome check in `raddleparser`, the perch branches of raddle approve and propose,
  and the perch refusals of the decision verbs are removed.
- **Family filing.**
  `convertRunEntry` and `endsAsFamilyProject` in `boardengine`, `shedrun`'s filing mark,
  and the reads of it in `battencli` and `loomcli` are removed.
  A raddle run now only ends its entry done in its own Raddle-File.
- **Docs and contracts.**
  `docs/overview.md`, the weaving glossary, the raddle proposal spec and the raddle stencils lose their arras and split-perch lines.
- **Profiles.**
  The starting profiles' `arras` blocks and `defaults.arras` are dropped from the template.
  A new reinterpretation, `runprofile.ArrasDroppedReinterpretationID` (`profiles-arras-dropped`), drops them from an existing hub's `profiles.yaml`,
  since a file still holding the blocks no longer loads.
  It replaces the earlier arras-default-only reinterpretation.

## What took its place

Nothing selected arras any more, since the board refused to offer it.
The design-first route it served is the `motif` recipe: its Discussion stores the decision record and leaves a Sketch, and the raddle run splits that Sketch.

## Design decisions

- An entry or stored record that names `recipe: arras` is refused or read as an unknown recipe, like any other unknown name.
  The earlier carve-out that let an entry already holding the recipe keep taking writes is gone.
- The `loom.split.*` keys stay in `loomengine.ConfigSpec` as retired entries, each under the category it held,
  so a hub's stored config that still carries one is reconciled rather than rejected.
  The `split_*` flat-key moves are dropped from the move table.
- The profiles reinterpretation flags each dropped block, because dropping it loses the settings the hub tuned in it.
  An entry written through an alias, a merge key or a YAML anchor is flagged for a hand edit and left as it is,
  while the other entries are still dropped.
- `boardengine.ClearProjectRunStatus` is removed, since it lost its only production caller with the filing.

## To check by hand

- Run `lym config` on a hub whose `profiles.yaml` still holds arras blocks and `defaults.arras`:
  the file should load afterwards and each drop should show as one flagged line.
  A file holding an arras block through an alias or anchor needs the hand edit the line names.
- Check a hub's `loom.yaml` that still sets a `loom.split.*` key, and confirm it reconciles without a refusal.

## Merge danger

**Door:** one-way
**Blast radius:** loom
