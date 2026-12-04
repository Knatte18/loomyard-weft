---
round: 1
entries:
  - key: record-step-refused-no-type-label
    status: closed
    finding: F1
    reason: "commit 7062967f7 adds `Labels: []string{\"enhancement\"}` to the `record` ImportRequest in internal/beamcli/dobbyintake_realgithub_test.go, so ImportIssue no longer refuses for a missing type label."
  - key: trust-helper-duplicated-and-restates-production
    status: closed
    finding: F2
    reason: "commit 7062967f7 deletes `authoredByOther`, adds the `realPinnedAuthor` literal, checks it in the ReadIssue precondition, and builds `wantPinned` as `Untrusted: login != realPinnedAuthor`."
---
