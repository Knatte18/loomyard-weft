---
round: 1
focus:
  - "Deleted TestCleanupVerb_ScratchSegmentSweepsTheAnchorOfASubpathHub in internal/cleanupcli/cleanup_integration_test.go: compare each of its rules (the .scratch link before and after --apply, its unchanged raw target, removal of the aged child at the prime's anchor) with the steps of the surviving flow, and settle whether each is still checked and can still fail."
  - "The surviving flow moved from Anchor \".\" to Anchor \"backend\": check the unchanged fixture seeding and assertions for paths built from a worktree root, and settle whether any existence or absence check now looks at a different location than the code under test, or passes without testing its rule."
  - "Rules the old root-anchored hub exercised implicitly: settle whether any behaviour of the cleanup verb or its segments at a root anchor was checked only by this flow and is now unchecked."
  - "Scope against the answer key: check the package's other test files for per-test or per-subtest hub, pair, repository or worktree setups that remain, and settle whether the fold covers what the decision record asks or, where little is shed, the change description says so."
  - "The decision record's Measure section: check whether the change description states processes, git calls and top-level tests before and after, and whether the commit message's claims about hub templates hold."
---

Seeded from the single commit since the base, which folds the subpath scratch test into the main cleanup flow.
