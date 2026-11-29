---
round: 1
entries:
  - key: scenario-restore-of-real-pull-request-unsafe
    status: closed
    finding: F1
    reason: "c0123330b: editPullRequest returns before any Edit when the first Status fails, restores in a defer under context.WithoutCancel with restoreTimeout, and TestRecordings_RealGitHub t.Errorfs a failed restore with the pull request, title and body"
  - key: compare-mode-diffs-free-text
    status: closed
    finding: F2
    reason: "c0123330b: editPullRequest returns {pr-title} and {pr-body}, replayScenario binds them to fixed values, compare mode diffs only Step, Failed and Value, and a title or body under six bytes t.Fatalfs"
---
