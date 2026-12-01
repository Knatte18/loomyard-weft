No findings.

- `AutonomyWithRefusalFromBoard` with slug `"b"`:
  - A board read failure returns from the chain builder, so it takes the same `autonomyReadFailed` path as a failed chain build. The result is `AutonomyOff`, a nil refusal and `read=false`.
  - An empty slug or the prime's own name gets the prime-only chain with no board read, as `TaskSettingChain` did.
- `tickBoard.readTasks` holds the mutex across `ReadTasks`, and a failed read leaves `read=false`. It returns the shared slice, but the chain builder only reads it into a fresh map, so concurrent callers are safe.
- `levelInTick` and `readLevelInTick` call `s.tick`, which would panic on a nil `tick`. `hubDobbyDepsStarting` is the only place that builds the stamps for those seams, and it sets `tick` before building `autonomy`. The stamp and `readLevel` paths still use the per-call read, and the existing `runAutonomyStamps` tests that build the struct without `tick` only use those paths.
- Ordering: `TickStarts` is called at the head of each tick (`loop.go:768`), and the `Runs`, `RunsOf` and `Severe.Level` calls I checked are in tick passes (`passes.go:312,325,429`). I did not verify that every `Runs` call in `dobbyengine` runs inside a tick.
- Test: I checked the red-check from the transcript. With `Severe.Level` pointed back at `readLevel`, the extended `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` fails at `dobbydeps_integration_test.go:1002` (got "full", want "false"). The post-`TickStarts` assertion also pins that a new tick reads the new value.

Tool calls: 1 grep over `internal/dobbyengine`, to confirm `TickStarts` and the `Runs`/`RunsOf` call sites are inside a tick, since my context lacked `dobbyengine`'s call sites.

Throwaway repositories created: none.
