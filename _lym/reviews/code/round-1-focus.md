---
round: 1
focus:
  - "internal/runpusher/newdeps_conditions_integration_test.go: for each step, does the state it starts from match what its old per-subtest hub and pair gave it? Check the three resets (failed-push record, hand-over mark, board) against everything each block writes, including what the board rewrite leaves compared with a freshly added pair."
  - "Same file: can each step still fail for the rule it names on the shared hub, above all the steps that want an empty reason? Settle whether a block that had no effect, or a reset that did nothing, would be noticed."
  - "Same file: is every check of the deleted table and its per-subtest assertions still made, including the PauseHolds checks moved ahead of the steps, and do the ordering and stop-on-failure claims in the test's doc comment match the code?"
  - "internal/runpusher test files the diff leaves alone: does any other test still build a hub, pair, repository or worktree per test or subtest, directly or through a local helper, that the decision record's Scope asks to fold?"
  - "The change description and commit message against the record's Measure section: are the before and after processes, git calls and top-level test figures stated where required, and is the commit message's claim about where the package's git calls came from supported?"
---

Seed for round 1. The diff is one commit touching one test file, so the risk lies in shared-fixture state and in scope and measurement against the decision record.
