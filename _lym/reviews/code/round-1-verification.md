---
round: 1
entries:
  - key: records-pull-refuses-branch-ahead-of-upstream
    status: closed
    finding: F1
    reason: "Commit 48eddf0c1 adds the IsAncestor(upstream, own.Tip) check in runHostRecordsPull (hostrecords.go:112) that returns nil before the fast-forward check, rewords the refusal to name a diverged branch, and updates the doc comment and PATTERN-tent-git-writes.md line 196."
---
