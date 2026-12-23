---
round: 2
entries:
  - key: hosted-board-and-fabric-pusher-starts-still-fork
    status: closed
    finding: F13
    reason: "3bba4ee01 and 7d58109ca: boardengine.SpawnSync and fabricengine.SpawnDetachedPush (which SpawnStatusPush calls) use hooks that HostPushersInProcess installs to run runpusher.Start, so the change description's claim holds"
---
