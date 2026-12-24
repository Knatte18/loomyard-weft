---
round: 1
entries:
  - key: start-test-scripts-board-claim-by-hand
    status: closed
    finding: F1
    reason: "602c99641: TestFreshStartCommitsWorktreeCreateThroughTheSeam (internal/battencli/predrive_test.go) claims through ClaimRunStart on a real SkipGit board, checks draft then starting status, and releases with SetStatus(nil)"
---
