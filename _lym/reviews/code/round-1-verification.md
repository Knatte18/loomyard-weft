---
round: 1
entries:
  - key: signed-release-never-reaches-farm
    status: closed
    finding: F1
    reason: "ed19bc6a9 adds ReplaceFacts.AwaitsOwnRelease (ReplaceEndAndStart with no active run, ReplaceLeave otherwise), set in decideListenerReplace from record.HeldFarms() across all peers, with both listener_test rows; b586a2d35 tests the wiring; summary.md names the replacement"
  - key: release-gate-key-named-short
    status: closed
    finding: F2
    reason: "e11a20a31 renders the key in placeTier's RouteHere cause in internal/gatecli/farmchoice.go with gateslot.ReleaseGateKeyName() in place of gateslot.ReleaseGateKey"
---
