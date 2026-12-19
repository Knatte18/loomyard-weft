# Fold ideengine's integration tests into flows that build each hub once

`internal/ideengine` led its test cost ranking for processes started by tests per package.
Most of that cost came from hubs and pairs built for each subtest.
This change folds those tests into a few ordered flows that build each hub once and check many outcomes on it.
Every rule the old tests checked is still a step of a kept flow.

Measured on the machine septim, over every test of the package, before and after the change:

| | Processes | Git calls | Top-level tests |
|---|---|---|---|
| Before | 1073 | 1073 | 11 |
| After | 597 | 597 | 8 |

The cost baseline follows the package down when the change lands, so the change itself sets no baseline.

## What changes

- `TestFabricVerbsRegenerateHubWorkspace`, `TestRegenerateHubWorkspace_WritesTheBuiltFiles` and `TestCloneReset_CountsTheEditorFilesAsLyms` become one test, `TestFabricVerbsRegenerateTheWorkspaceFiles`.
  Its steps run in order over one hub copy:
  add, regeneration records, a failed regeneration, remove, prune, anchor change, a failed remove and checkout.
  The `--reset` clone check is its last step, over a one-repository hub of its own.
  The flow adds four pairs where the old tests added nine.
- The anchor change re-anchors a pair of the shared hub after committing `sub/.keep` on that pair's branch.
  The package's own hub template, which existed only for that check, is gone.
- `TestSpawnScenario` runs every task and beam step on one pair instead of one pair per step.
  The pair is marked a beam after the task steps.
  Each check function now works on the pair it is given and resets only the state it asserts on:
  the `.vscode` directory, the beam workspace file, or a `.gitignore` that leaves `.vscode/` unignored.
- `TestSpawnAnchoredScenario` becomes the `SubdirectoryAnchor` group of `TestSpawnScenario`.
- `TestMenuScenario` reuses two worktrees across its steps instead of adding and removing five.
  Its selection step now also asserts which folder it launched and the board title it lists.
- The child pair forked from the beam is removed with `RemoveLocal` on cleanup, so it skips the store housekeeping.

## Design decisions

- The steps of each flow build on one another, so a failed step ends its flow rather than running later steps on an unknown state.
  The checkout step switches the prime and corrupts its `_lym` junction, so it runs last on its hub.
- The remove that the old tests drove with `RemoveLocal` on a beam is now `Remove` on the flow's beam pair.
  Both go through the same refusals and the same regeneration that drops a marked beam file.
- `TestSpawnScenario`'s subdirectory-anchored hub is still built with `hubforge.NewHub`.
  Copying a template of that shape would also build the template, which costs more for a single use.

## Merge danger

**Door:** two-way
**Blast radius:** tests
