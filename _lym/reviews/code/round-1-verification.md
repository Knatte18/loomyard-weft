---
round: 1
entries:
  - key: join-test-earlier-revision-premise
    status: closed
    finding: F1
    reason: "4400f3ca6 makes internal/peercli/join_test.go:610-611 call ranWindows(3) under a comment on the scripts below revision 4; statusFeedRevision stays 4, and lym gate test ./internal/peercli passes"
---
