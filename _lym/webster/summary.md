# Fabric core: add, checkout, clone, junctions and the hub workspace move to the core

All batches of the plan are recorded `done`, and each reported a passed batch gate.
No digest listed a pattern departure or a rename, and no batch gate failed.
The scope guard's deviations are files changed outside a batch's own targets, and are informational.

- **01-hub-workspace-layout** (card 1, head `ea6119320`): moved the hub workspace layout and stale beam file rules into `fabriccore`.
  No deviations.
- **02-workspace-builder-seam** (card 2, head `7f2a9f74f`): built the hub workspace file through the IDE module's builder seam and cut `internal/vscode` out of `fabricengine`.
  Deviations: `internal/fabricengine/hubworkspace_integration_test.go`, `internal/ideengine/spawn_hub_integration_test.go`, `internal/ideengine/workspacefile_integration_test.go`, `internal/ideengine/workspacefile_test.go`.
- **03-fabric-test-imports** (card 3, head `75538d10f`): dropped the clone, worktree seam and run-records tests' imports above fabric.
  Deviations: `internal/fabricengine/add_runrecords_integration_test.go`, `internal/fabricengine/clone_singlerepo_integration_test.go`, `internal/fabricengine/worktreeseam_integration_test.go`, `internal/testkit/fabrickit/worktreeseam.go`.
- **04-exclude-and-name-rules** (card 4, head `31e86d8f5`): moved the exclude-line and name-set rules into `fabriccore`.
  Deviations: `internal/fabricengine/structuraldirs_test.go`.
- **05-junction-and-scratch-rules** (card 5, head `e7e73fad0`): moved the junction, scratch link and unwire rules into `fabriccore`.
  Deviations: `internal/fabriccore/junctions.go`, `internal/fabriccore/scratchlink.go`, `internal/fabricengine/scratchlink.go`, `internal/fabricengine/scratchlink_integration_test.go`.
- **06-pair-branch-rules** (cards 6 and 7, head `df5dd1c6b`): made the pair-branch read a core flow and moved the add pre-flight rules into `fabriccore`.
  Deviations: `internal/fabricengine/pairbranch.go`.
- **08-add-flow** (card 8, head `13c2c49e0`): made add a core flow with its rollback as the inverse action list.
  Deviations: `internal/fabriccore/add.go`, `internal/fabriccore/add_test.go`, `internal/fabricengine/add.go`.
- **09-checkout-flow** (cards 9 and 10, head `0bdbabbc4`): made checkout a core flow and moved the clone's refusals and ways forward into `fabriccore`.
  Deviations: `internal/fabriccore/clonerules.go`, `internal/fabricengine/checkout.go`, `internal/fabricengine/clone.go`.
- **11-clone-flow** (cards 11 and 12, head `646eb3575`): made the clone a core flow and ran fabric verbs through the `lym` binary to show its seams are installed.
  Deviations: `cmd/lym/uncontainedwrite_test.go`, `internal/fabriccore/cloneflow.go`, `internal/fabricengine/clone.go`, `internal/fabricengine/cloneflow.go`, `internal/fabricengine/resetsubpathcheck.go`, `internal/fabricengine/shortnamebinding.go`, `internal/fabricengine/shortnamebinding_test.go`.
