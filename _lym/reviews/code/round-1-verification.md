---
round: 1
entries:
  - key: unreadable-record-test-hand-writes-hubregistry-record
    status: closed
    finding: F1
    reason: "ee855823f drops the os.WriteFile of hubs.json for hubregistry.Record plus permkit.Chmod 0o000; 56e583a2e keeps that as row AnUnreadableRecord of TestOtherHubBoltDirs_ListsNoneAndWarnsWithoutARecord in internal/reedcli/retile_test.go"
---
