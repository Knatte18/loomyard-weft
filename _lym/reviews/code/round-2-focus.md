---
round: 2
focus:
  - "internal/fabriccore/removal.go, the removal of the slug's own records and code branches (removalOwnBranchActions, Removal, removalHandOver, RemovalFailure, RemovalResult): for a refused or failed tag or delete at each position, which later actions still run, what is handed to the teardown child, what is reported, and whether a re-run reaches what was left"
  - "internal/fabriccli/fabric.go (removeFields and the remove help text) and internal/fabriccli/doc.go: whether the envelope and documentation agree with RemoveResult and with what _lym/landing/summary.md claims a removal reports and deletes"
  - "internal/fabriccore/removal_test.go and internal/fabricengine tests: which test would fail if the hand-over's engine read of other runs' landings (readParentAhead in internal/fabricengine/handover.go) used a wrong range or slug filter, if a failed own records tag no longer ended the removal, or if the own code branch lost its unlanded-work gate"
  - "internal/runpusher/parent.go (payOwedSteps) and ResetParentToOrigin in internal/fabricengine/destroy.go: whether a landing made on the parent between the ahead check and the reset survives, as the board entry's demand that the resetting step keep commits it did not make requires"
---
