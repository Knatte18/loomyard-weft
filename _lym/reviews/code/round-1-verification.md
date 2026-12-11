---
round: 1
entries:
  - key: grants-filename-literal-repeated
    status: closed
    finding: F1
    reason: "Commit 8f8c83edc adds const GrantsFileName = grantsFileName in export_test.go:12 and agentpolicy_test.go:30 now declares var agentPolicyPath = filepath.Join(\"agentpolicy\", tenting.GrantsFileName), so the grants.yaml literal is gone from that site."
---
