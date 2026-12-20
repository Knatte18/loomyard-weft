---
round: 1
focus:
  - "internal/shedcli/parity_test.go, shared task pair: for each step, trace what earlier steps leave in the pair or hub (status file, pause conditions, rewritten board loom.yaml, hub stamp, seeds, trace or lock files) and settle whether the step can now pass for a reason other than the one it names, compared with the fresh pair it had before."
  - "internal/shedcli/parity_test.go, parityLightweightWiringStatusSucceedsWhenRunRefuses: it now runs last on a pair the earlier steps used. Settle whether the non-zero exit of shed run still comes from the broken loom.yaml, so that the proof still distinguishes lightweight wiring from full wiring."
  - "internal/shedcli/parity_test.go, the runBoth steps (run without a status file, status seeded, pause seeded, the two batten steps): settle whether both paths agreeing could now mean both answer the same unintended refusal caused by leftover state."
  - "internal/shedcli/parity_test.go, staleStampReconcilesBeforeALoomRecipeArms folded from the deleted stalestamp_integration_test.go: settle whether it still fails if the reconcile before arming is removed, whether every assertion survived, and whether its effect on the hub leaves later steps testing what they say."
  - "internal/shedcli/parity_test.go, TestParity_Scenario doc comment and the file header: check each stated ordering dependency against the code, including any order the steps rely on that the comment does not name."
  - "Scope and measure against the decision record: settle whether any per-test or per-subtest hub, pair, repository or worktree build remains in internal/shedcli, and whether the change description states processes, git calls and top-level tests before and after, obtained as the record and its parent additions direct."
---
The diff is test-only and moves every real-hub case onto one hub and one task pair, so the main risk is state carried between steps weakening what a step proves.
