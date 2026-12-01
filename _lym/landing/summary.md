# Changed paths pick the Code-Review budget and widen the own-scope gates

A run's review rounds came from the run profile picked before the run started, and its gate scope came from the gate key alone.
Neither looked at what the run changed.
This change adds a hub-wide `gate.risk` mapping that ranks a task's change by the paths it touches.
The rank then sets two things before Finalize: the Code-Review bounce budget, and whether the writer's and fixer's gate calls also run the packages that depend on the change.

## What changes

- `gate.yaml` gains `risk: {high_paths, low_paths, high_profile, low_profile}`.
  The patterns match the way `inert_paths` patterns do.
  All four keys are guard keys, so only the hub file sets them.
  The template leaves both lists and both profiles empty, so a hub that does not set them sees no change.
- `gateslot.Config.RiskOf` ranks a change:
  - `high` when one path matches `high_paths`;
  - `low` when every path matches `low_paths`;
  - none for any other change, and for an empty one.
  `Config.RiskProfile` returns the profile the hub names for a level.
  `Inert` and the risk patterns share one matcher.
- `gatecli`: a `--gate` key of scope `own`, such as `darn-write` or `code-burler-fix`, widens to the diff scope when the change ranks high.
  The diff scope is the changed packages and every package whose build or tests reach them.
  The change is read from the merge base with the parent branch to the working tree.
  The call prints a line saying the scope widened.
  Any other change keeps the changed packages alone.
- `loomengine.ApplyCodeBudget` copies a run profile block's `loom.code.max_bounces` and `loom.code.hard_max_bounces` onto the loaded config.
  A key the block leaves out keeps its layered value.
- Loom wiring (`internal/loomcli/riskbudget.go`) ranks the task's committed diff, from the task's merge base to HEAD.
  When the level names a profile, the run takes that profile's Code-Review budget for its recipe.
- Docs: `gateslot`, `gatecli`, `loomcli` and `runprofile` package docs, the `gate.yaml` template comment, and `docs/overview.md`.

## Design decisions

- "Gate scope before Finalize" is read as the gate calls made before Finalize: the writer's and the Code-Review fixer's, whose keys have scope `own`.
  A high-risk change widens them to the packages that depend on it, so a break in a dependent package shows up while the writer or fixer can still fix it.
  A low-risk change keeps scope `own`.
  Finalize keeps scope `all` whatever the rank, so no landing runs fewer tests than before.
- The profile a level names sets only the Code-Review bounce budget.
  It does not set models or fans.
  Its keys win over the run's own budget, including one from the task's own profile or run settings.
  The point of the change is that the rank decides the depth, not the choice made before the run.
- The level is read again at every wiring rather than fixed once.
  A fix commit that touches a high-risk path therefore raises the budget for the rounds after it.
- A profile that has no block for the run's recipe leaves the budget as it is.
  A recipe with no Code-Review perch therefore never fails.
  An unknown profile name fails the wiring with an error that names the `gate.risk.*_profile` key and `lym config gate`.
- The risk mapping sits in `gate.yaml`, a hub-wide guard module, so a task cannot lower its own rank.
  The profile names point into `profiles.yaml` and are checked where a run reads them, not when `gate.yaml` loads.

## To check by hand

- An unknown profile in `gate.risk` fails every loom wiring, including the status and pause verbs.
  Check that this loud failure is wanted, rather than a logged warning that keeps the run's own budget.
- The budget is laid over only in loom's wiring.
  Readers of `loom.code.*` outside that wiring were not checked, and they still see the run's own budget.
- No test was run while writing the change.
  New tests:
  - `TestConfig_RiskOf` (gateslot, tier0);
  - `TestApplyCodeBudget` (loomengine, tier0);
  - a high-risk row in `TestGateTest_Scopes` (gatecli, tier1);
  - `TestWithRiskBudget_FollowsTheTaskChange` (loomcli, tier1).

## Merge danger

**Door:** one-way
**Blast radius:** gate

Once a hub file holds the new `gate.risk` keys, reverting the commit leaves a hub file holding keys the template no longer has.
