---
round: 1
entries:
  - key: raddle-filing-path-judges-no-gate-calls
    status: closed
    finding: F1
    reason: "4b77adcf9: openHubBoard (loomcli/raddlewiring.go) sets cfg.GateCallRefused = gatecli.RunAgentCallJudge(location) and the File seam's FileRaddle runs on that board; boardcli sets the same judge in setLayoutSeams and gatecall.go is deleted"
---
