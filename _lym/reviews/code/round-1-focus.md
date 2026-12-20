---
round: 1
focus:
  - "internal/preflightshed/preflight_integration_test.go, shared-hub step order: for each step of TestPreflight_Scenario, does it still start from the state its deleted test relied on? Trace what the earlier steps leave behind (lock file and lock dir, the broken-config commit and its revert in pair-b's records, any partial reconcile effects, the stamp), and whether each step can still fail for the reason it names."
  - "Same file, reconcile reach: in the held-lock, unparseable-config and stale-stamp steps, is the hub reconcile actually attempted and the intended path taken, given what each step asserts and the order it runs in? Also settle whether the clean and dirty steps now run on a hub state that changes what they check compared with the old prime-only, unstamped hub."
  - "Dropped cancelled-context step: compare every assertion of the deleted step with TestCall_CancelledAtEntryReturnsErrorNotStuck and the production Call path. Is each rule still checked, as the answer key asks, and do the commit message's claims about it hold?"
  - "Comments in the rewritten file: do the file header, the TestPreflight_Scenario doc comment and the in-table comment match the code and the repository's comment conventions, including any rationale lost with the deleted comments?"
  - "Scope and Measure: does any other test in internal/preflightshed still build a hub, pair, repository or worktree per test or subtest? Does the change description state processes, git calls and top-level test counts before and after as the decision record asks, and say so if the fold sheds little?"
---
Seed focus for round 1. The diff is a single commit touching one test file, with no production change.
