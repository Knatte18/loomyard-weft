```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. Inside an area with a button on, the daemon starts before the supervisor is asked for the relay. Pinned by the `TestEnsureRelay/InsideAnAreaStartsTheCreelDaemonThenAsksTheSupervisorToStartAndSpawnsNothing/ButtonOnStartsTheDaemonBeforeTheRelay` row. It asserts the order `[creel start]` (`internal/slackengine/relay_test.go:1247`, `:1272`).
2. A failed daemon start sends no supervisor request and returns the error. Pinned by the `FailedDaemonStartAsksForNoRelay` row (`relay_test.go:1249`). `errors.Is` checks the wrapped cause, and the steps assertion checks that no `start` follows.
3. With no button on, neither the daemon nor the relay starts. Pinned by the `NoButtonOnStartsNeither` row (`relay_test.go:1248`).
4. Each of the three callers passes a non-nil `startCreel` built from its own hub's location. This is the fix the task exists for. No test covers it. The table goes through `StarterWithArea`, never through `orchcli.relayStarter`, the anchor change's `StartRelay` or `beamcli.ensureSlackRelay`. A caller that passed `nil`, or dropped the call, still compiles and passes every test. Inside an area it would panic at `start.go:320`, or the relay would wait on its first read again.
5. The in-area `whileAway` path and the status branch (daemon started even when the supervisor reports the relay live or the presence terminal) have no test. Every row passes `whileAway=false` and leaves `status` nil (`export_test.go` `NewStarter`). These are not critical: nothing is lost or corrupted, so this is no finding under the lens.

**Narrow tests and loosened checks**
- The rewritten subtest folds three distinct behaviours into one table under the existing `TestEnsureRelay`. It adds no narrow test.
- The old single assertion `asked == [start]` became the stricter `[creel start]`, so no check was loosened.
- `slackcli` had no test of `startCreelForAreaRelay`, so its removal drops no coverage.

**Findings**

- **MEDIUM, design.** Location: `internal/slackengine/relay_test.go:1236` (callers at `internal/orchcli/start.go:653`, `internal/fabriccli/anchordeps.go:288`, `internal/beamcli/dobbydeps.go:1191`).
  - Summary: no test reaches any of the three callers, so a caller that passes `nil` or skips the daemon start goes uncaught.
  - The board entry asks for exactly this: "a test that starts the relay through one of them on a hub whose daemon is down" (`_lym/discussion/decision-record.md:14`).
  - The diff's only test stubs `startCreel` at the engine seam (`relay_test.go:1264`).

No throwaway repositories created.

Tool calls:
1. Read `internal/slackengine/relay_test.go` 1160–1349, for the `ensureHarness` setup and the sibling `TestEnsureRelay` subtests the manifest held only as grep lines.
