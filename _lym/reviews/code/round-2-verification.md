---
round: 2
entries:
  - key: empty-run-ledger-stand-in
    status: closed
    finding: F11
    reason: "c1a34776b removes emptyRunLedger, its registration and the gone row from broadsync_test.go; no RegisterBoltReplayer or RunLedger remains in fabricengine tests, the doc comment reads 'The last is', and summary.md names TestPush_BoardReplay for the gone class."
---
