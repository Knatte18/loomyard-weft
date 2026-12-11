---
round: 2
focus:
  - "Detached starts: for each of the Slack relay, board server, orch, drift, loopkeeper, batten, fronttask and areacli starts (non-test callers of `proc.Detach` or `proc.DetachBreakaway`, and any detached start that bypasses them), settle whether a lym verb run by an agent inside a tent can reach it, and whether what it starts is a hub daemon the answer key covers."
  - "Tent refusal way forward: at `internal/hubgeom/areaboot.go` (`RefuseHubDaemonInTent`, `RefuseHubDaemonFromSession`) and each caller, including `internal/gatecli/pair.go` and `internal/gatecli/farmssh.go`, does the command the refusal names actually start the daemon that was refused?"
  - "Fabric commit pusher: `SpawnDetachedPush` in `internal/fabricengine/spawn.go`, called from `internal/fabricengine/commit.go`, starts the `loom pusher` process. Settle what it does inside a tent, whether that matches the goal and the change description in `_lym/landing/summary.md`, whether an owed push is still made, and whether the fabric boundary rule in `PATTERN.md` holds."
  - "Tent skips and refusals on ordinary paths: in `startFarmInBackground` (`internal/gatecli/farmssh.go`), `starter.start` (`internal/runpusher/start.go`) and `SpawnSync` (`internal/boardengine/spawn.go`), check when a refusal or log line fires relative to whether a start was due, and whether a skipped start is visible."
---

The detached-start enumeration was not settled for every caller in the round just judged.
