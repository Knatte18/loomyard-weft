---
round: 2
focus:
  - "Branch deletes under the destruction gate: do the tests through exported fabric verbs (see internal/fabricengine/broadguards_test.go) fail if the mapping of a core action's Owner and Dirt fields in internal/fabricengine/destroy.go (branchOwnershipOf, branchDirtinessOf) would let a branch holding unlanded work be deleted, and does any test added there reach the delete it claims to guard?"
  - "Removal after a failed worktree outcome (internal/fabriccore/removal.go): for each failing action, records prune with an unresolved records root included, do the later task-branch delete and hand-over, and the reported failure, match what the verb did at base aabc7b09d?"
  - "Add under --skip-git and --skip-push (internal/fabriccore/add.go, internal/fabricengine/runners.go): does every runner add reaches consult origin only where the base add did?"
  - "Runners shared between verbs (internal/fabricengine/runners.go, runLockDirRestore among them, used by add and reconcile): does each verb's mutation record match the base kind for kind?"
---
