---
round: 2
focus:
  - "Test size over `git diff 4dc99a25dc5d3e8dbaaab97f2df61598be5462c6..HEAD`: does each part's fabric test code shrink, as the decision record's entry on cutting fabric's test code asks? Measure with `git diff --numstat` over `*_test.go` and `internal/testkit/`, per package, counting the tests moved to internal/ideengine."
  - "Tests removed or merged in the range, across internal/fabricengine, internal/fabriccore, internal/fabriccli and internal/ideengine: is each removed assertion still held, on the same behaviour and no looser, by a test that would fail if that behaviour broke?"
  - "internal/fabricengine/cloneflow.go `createHub`: for a clone without `--reset` where the hub path appears during the origin probes, does the printed refusal and its way forward match what the base printed, for a completed hub, a hub holding work and a hub whose contents cannot be read?"
  - "Supplied `--shortname` validation in internal/fabricengine/cloneflow.go (`validateShortname` and each call site): would a test fail if the `agentname.ValidateShortname` call were removed from any of them?"
  - "internal/fabricengine/add.go `readBranches` and `undoRecordsWorktree`: would a test fail if a rolled-back add deleted a records branch that existed before the add?"
  - "internal/fabricengine/add.go `addSteps.verdictError`: is each mapping from a stop kind to a typed error (task-side `ErrNotLive`, `ErrRecordsWorktreeNotPair`, task-side `ErrAdoptLocalCheckedOut`) held by a test that reaches the engine's mapping?"
---

Where a test was added to close a coverage gap, check it against the rubric's test economy bullet as well.
