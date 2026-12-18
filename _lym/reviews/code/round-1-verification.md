---
round: 1
entries:
  - key: flood-threshold-counts-only-unnamed
    status: closed
    finding: F1
    reason: "Commit 17768d108 makes intakeStart collect untrustedOpen (every unrecorded untrusted open issue, named ones included) and test len(untrustedOpen) > FloodThreshold; docs, help and summary no longer say left-out issues do not count, and the test has the 21-with-#21-named flood row and a 20-total no-flood row."
---
