---
round: 1
focus:
  - "D8 surviving rows: for each W, P, G and U row the record lists, find the step in TestLocalWrites, TestPushAndFetch or TestRemoteRefsLock that holds it, and settle whether that step would still fail if the guarded behaviour broke, given that the flows share one repository and earlier steps leave state behind."
  - "Deleted against added: compare each removed test and table row with what replaced it, and settle whether any assertion that alone guards W, G, P or U is gone without being kept or named; check the Loosened-Check reasons and the change description's 'No longer checked' list against the code they describe."
  - "Remote-refs lock flow: settle whether starting all waiting calls behind one held lock still proves that each fetch, pull and push method waits and writes only after release, that a tracking ref moved past the pushed commit stays, and that a linked worktree shares the lock, without depending on timing."
  - "Methods with several callers of one rule: settle whether each refusal stays checked for every method that must make it, including the invalid-argument table rows and the leased deletions of branches and tags."
  - "Change description figures: D12 wants before and after production lines, test lines, top-level tests and tier1 git calls; the description says its git-call count was measured before the last commit changed TestLocalWrites. Settle whether the stated figures hold for the current tree."
  - "Stale mentions and comments: settle whether any comment, pattern, doc or guard list outside historical research records still names a deleted test or test file, and whether the two rewritten comments in pull.go and the new test comments are true and follow the comment conventions."
---

Seed focus for round 1. The diff is test-only apart from two comments in pull.go, so the main risk is a guard lost in the fold.
