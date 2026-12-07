---
round: 2
entries:
  - key: run-go-over-file-length-cap
    status: closed
    finding: F13
    reason: "8cf3297af leaves internal/gatecli/run.go at 999 lines with no ratchet entry; report calls tierResult.toolSkipHost (farmroute.go), which names the same host as before"
  - key: tierrun-go-over-ratchet-entry
    status: closed
    finding: F14
    reason: "930280fe7 joins comments and the two bool fields in tierResult, leaving internal/gatecli/tierrun.go at 1064 lines, equal to its unchanged ratchet entry"
---
