# Remove the retired arras recipe and everything only it reached

The `arras` recipe discussed a task, split its decision record into entries under a review perch of its own, and could turn the task's own entry into the project of the family it filed.
It had been retired from use, but its code still ran on every load: it was registered and armed, its config keys were read, and raddle carried a whole mode for it.
This change removes it and every path only it reached, which frees the name.

## What selected it, and what took its place

Nothing selected it any more.
The board refused a write that gave a new entry `recipe: arras`, no starting profile or default covered it, and `lym shed` left it out of the names it offered.
Only a hand-written seed or an entry that already held the recipe could still start a run.
The route that replaced it is `motif`: a tapestry-sized note runs a Discussion that leaves a Sketch, and its raddle run splits the Sketch into entries the operator approves, or files them itself in auto mode.

## What goes

- **The recipe and its names.**
  `contracts/recipes/arras-recipe.yaml`, `recipes.ArrasRecipe`, `shedrun.RecipeArras` and its registration in `loomrecipe`, the `lym shed` arming table and batten's admitted child recipes all go.
  `shedrun.OfferedRecipeNames` goes too, since every recipe is now offered, and so does the board's arras refusal.
  A seed or entry naming `arras` is now refused at the seed as an unknown recipe, like any other unknown name.
- **The family filing.**
  This was a raddle proposal of shape `project` under the run's own entry.
  It goes along with `boardengine`'s entry conversion and its run-lock and record-upsert allowances, `shedrun`'s filing mark, and every reader of that mark: the run's status writes, and batten's start guard, commit paths and cleanup.
  A grouping project on record is now always refused at a batten start.
- **The split perch and raddle perch mode.**
  These were the `Raddle-Review` segment and its `Raddle-Bouncer`, `Raddle-Burler-Review` and `Raddle-Burler-Fix` rows, their names, interrupt policies, segment wiring and `loom-rubric-raddle-review` stencil.
  The `loom.split.*` keys go, with the `split_*` rows of loom's move table.
  `loomengine.RaddleModePerch` goes, with `loomrecipe.HoldsSplitPerch`, the RaddleWrite `SplitPerch` seam, `raddleparser`'s `Perch` flag and `perch-outcome` check, the perch branches of `raddle-propose` and `raddle-approve`, and the decision verbs' perch refusals.
  The autonomy table's split-approval row (`stopclass.ActionSplitApproval`) goes too.
  A raddle run now runs in auto or interactive mode.
- **The hub profiles' arras entries.**
  The `profiles-arras-dropped` reinterpretation replaces `profiles-arras-default-dropped`.
  It drops every profile's `arras` block and `defaults.arras`, flagging each drop, because a block holding `loom.split` keys would otherwise keep `profiles.yaml` from loading.
  An entry written through an alias, merge key or anchor is flagged for a hand edit and left as it is.

Research reports under `docs/research` are unchanged, since they record past runs.

## Design decisions

- The removal covers the machinery only arras reached, not just the recipe's name.
  The split perch, perch mode and family filing had no other route in, so leaving them would have kept the same hidden use alive.
- The profiles drop uses a new reinterpretation ID rather than widening the old one.
  A hub that already ran `profiles-arras-default-dropped` still has to lose its tuned arras blocks, and a marker runs only once.
  The retired name is held in one unexported constant in `runprofile`, since no recipe constant names it any more.
- A hub that still holds a `loom.split.*` key, or a flat `split_*` key, gets the ordinary unknown-key warning and keeps the key until the operator's `lym config reconcile`.
  No move table names those keys any more.
- The glossary keeps the weaving term `arras` and marks it free.

## Merge danger

**Door:** one-way
**Blast radius:** loom
