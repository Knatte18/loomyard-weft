---
round: 1
entries:
  - key: status-line-kind-is-role-not-row-name
    status: open
    reason: "F1 is deferred in the fixer report and no fix commit touches it; the kind is still the role, not the row name."
  - key: read-usage-test-only-in-production-file
    status: closed
    finding: F2
    reason: "Commit 132c42803 deletes readUsage from accountstore.go; accountstore_test.go reads readCacheRecord[usageRecord](usageFilePath(...)) at its three sites and no readUsage remains in claudeengine."
  - key: hub-account-dirs-seam-stands-in-for-hubregistry
    status: closed
    finding: F3
    reason: "Commit 0723944c4 removes the hubAccountDirs field and its branch; machineusage_test.go records real hubs through hubregistry.Open and Records.Record and seeds per-hub records at fabriclayout.ClaudeAccountsDir, so recordedHubAccountDirs is driven."
---
