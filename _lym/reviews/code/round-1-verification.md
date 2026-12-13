---
round: 1
entries:
  - key: approval-store-path-redeclared
    status: closed
    finding: F1
    reason: "1b807fc60 deletes brokerApprovalStoreBeneathHome, the home-store path and the os/user import from smoke_broker_test.go; approveTenter now uses a test-owned store stamped by -X (kept by 6eda79e2e), so tenter's store path is no longer declared twice"
---
