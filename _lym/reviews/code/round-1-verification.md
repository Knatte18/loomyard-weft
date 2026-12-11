---
round: 1
entries:
  - key: zero-friction-timeout-restart-loop
    status: closed
    finding: F1
    reason: "Commit 9fcff2b53 resolves timeout_min 0 to shuttle RunTimeoutMin in beamcli/dobbyagents.go, makes prepareReflection start nothing when TimeoutMin < 1, floors the failReflection backoff at one minute, documents the 0 case, and adds the AZeroTimeoutStartsNothing test row."
---
