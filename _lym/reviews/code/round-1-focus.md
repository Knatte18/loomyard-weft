---
round: 1
focus:
  - "internal/machinecli/start_integration_test.go, TestStart_HandsEachPlacedWindowToThePlacementChild: the two rows now share one hub and pair. Settle what state the first row leaves behind (hub records, places file, sessions, processes) and whether the second row's assertions can still fail for the reasons they failed on a fresh hub."
  - "internal/machinecli/sweep_integration_test.go, TestName_SweepsHubs: the rename and forget steps now run on what earlier steps left in one fixture. Compare each step's assertions and preconditions with the base version, and settle whether any can now pass vacuously or no longer checks the rule it did."
  - "Both changed flows: settle whether the failed-step-ends-the-flow rule of the answer key holds for every way a step can fail, and whether the new doc comments describe the order and the shared state correctly."
  - "Scope: look beyond the two changed files for other internal/machinecli tests that build a hub, pair, repository or worktree per test or subtest, including through shared helpers, and settle whether each one left unfolded is justified."
  - "Change description and commit message: settle whether they state processes, git calls and top-level tests before and after as the record's Measure section and its farm-baseline decision ask, say so if the fold sheds little, and whether the measured tier runs the changed tests."
---
Round 1 seed. The diff touches two integration test files and no production code.
