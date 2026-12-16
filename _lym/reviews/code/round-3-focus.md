---
round: 3
focus:
  - "internal/fabriccore/cleanup.go CleanupEntries, internal/fabricengine/cleanuporiginonly.go readOriginOnly and internal/fabricengine/cleanup.go readUnderLock: does a weft branch only origin holds, whose slug has a local set-aside tag on a commit whose origin record carries the review mark, come out as a skipped entry with a reason and never get archived or deleted on origin? Does a tag whose commit lacks the mark keep nothing, and does a tag or record that cannot be read keep the branch?"
  - "internal/fabriccli/cleanupremove_integration_test.go CleanupRemoteSweepsAWeftBranchOnlyOriginHolds: does a test cover both the kept review-author branch and the unmarked-tag branch that is swept? Do pattern/PATTERN-pair-remote.md's review-pair section, the cleanup help Long in internal/fabriccli/fabric.go, internal/fabriccli/doc.go and the Cleanup bullet in pattern/PATTERN-fabric-boundary.md state the rule and its two accepted gaps, and does the help Long stay within the byte cap cmd/lym/clitree_test.go sets?"
  - "internal/fabricengine/cleanuporiginonly.go runNeed: does a branch name that also equals one entry's slug still yield to another entry's standing or elsewhere-owned run that its name ends in, and does the integration test and the Cleanup bullet in pattern/PATTERN-fabric-boundary.md agree with the code, with the broken sentence pair in that bullet repaired?"
---
Round 3 checks the two open items from round 2 and any text the fixes touch.
