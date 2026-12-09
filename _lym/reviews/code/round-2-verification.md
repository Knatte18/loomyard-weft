---
round: 2
entries:
  - key: host-wait-uncapped-for-agent-calls
    status: closed
    finding: F1
    reason: "Commit 3cf0b6cf3 makes `installHostWaitLimit` in cmd/lym/main.go install the OnceValue cap for every strand process that is not internal or detached, resolving dirs via `resolveLocation` and falling back to empty `configengine.Dirs` with a Debug log, and `KeepWarm` always answers a bounded cap."
---
