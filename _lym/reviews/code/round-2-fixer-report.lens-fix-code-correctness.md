```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F11, F12 and F13. I traced it from context and ran no tests.

1. **LOW**: `startHostedBoardPusher` and `startHostedWorktreePusher` (`internal/loomcli/pusher.go`) lose their errors with no log line.
   - Case: `primeOfHubHolding` fails on a git error, or `ResolveWorktree`, `TargetOf` or `runpusher.Start` fails. The helper returns the error.
   - Two main callers discard it: `eventRecorder` (`_ = SpawnSync(boardPath)`, `internal/boardengine/events.go`) and `internal/fabricengine/commit.go:137` (`_ = spawnDetachedPushFn(...)`).
   - The paths these replace logged the failure themselves: `spawnSync` logs "board pusher spawn failed", and `startDetachedPush` logs "spawn detached push failed".
   - A hosted start that fails on an event append or records commit now leaves no trace. A `logger.Warn` in the two helpers would restore it.

2. **LOW**: no test covers the F13 wiring in `HostPushersInProcess` (`internal/loomcli/pusher.go`).
   - Deleting both `InstallHostedBoardPusher` and `InstallHostedPusher` calls, which brings F13 back, fails no test. So would a `startHosted*` helper that builds the wrong target.
   - The new rows in `spawn_linux_test.go` and `spawn_test.go` install their own stubs, so they prove only that the hooks are honoured.

Nothing else turned up:
- **F11:** for the in-process row, `endHolder` declines and `noteTakeoverFailed` reads `InProcess` and writes the new reason. The stale-record row keeps the old reason. `start.go` keys on `TakeoverFailedAt`, not on the reason text.
- **New hook tests:** each fails if its hook call in `SpawnSync` or `SpawnDetachedPush` is removed.
- **Flags passed to the hosted start:** they match what the spawned verb would have received, and the helper resolves them the same way the verb does.

No further tool calls, and no throwaway repositories created.
