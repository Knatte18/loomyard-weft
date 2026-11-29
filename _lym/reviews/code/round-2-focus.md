---
round: 2
focus:
  - "Test size against the answer key: measure with `git diff --numstat` the `_test.go` lines of internal/fabricengine, internal/fabriccore and internal/fabriccli over the review range, and settle whether the result meets the added entry 'The restructure cuts fabric's test code, it does not only move it' and the matching acceptance criterion, or whether a recorded ruling from the run's parent covers it."
  - "Test removals and cuts in internal/fabricengine and internal/fabriccore: for each assertion or row removed from a test that exists at the review base, settle whether another test still holds the same behaviour no looser or a Loosened-Check trailer names it with a measured cause. Include the local anchor-marker commit being skipped in TestIntegrateWeft and ReadTaskPatch dropping a skipped untracked file in TestFabric_ReadTaskPatch."
  - "New and changed tests in internal/shedengine, internal/pairteardown, internal/adoptcli and internal/fabricengine: settle whether each follows PATTERN-test-stand-ins (the board's record in internal/shedengine/takeoverrun_integration_test.go included), pins behaviour no other test covers, and sits in the lowest tier that reaches it."
  - "Test support and dead code left by the diff: settle whether internal/testkit/takeoverkit, its package doc, the rows under docs/research/no-fake-other-modules*, and ErrUnmergeableState in internal/fabricengine/mergeerrors.go with its handling in internal/mergeresolve/mergeresolve.go still match who uses and produces them, with no dangling reference after any removal or move."
---

The entries cover the areas where a fix changes test code or removes code, which no fresh reviewer has yet seen.
