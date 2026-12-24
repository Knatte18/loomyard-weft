---
round: 2
entries:
  - key: cleared-status-test-scripts-run-unfinished-seam
    status: closed
    finding: F8
    reason: "9f918dff9 (imports ordered in 395b8b84f) removes the stubbed-seam row from runlock_test.go and drafts the cleared entry through hubboard.Config in cancelflow_integration_test.go, requiring *RunDraftError and a nil status; tier1 on internal/battencli passed"
---
