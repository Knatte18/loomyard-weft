```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests — per critical behaviour, the test that pins it.

**Critical behaviours → pinning test**

1. Computed-rm guard judges only rm's own arguments (issue #381 fix) → new rows in `TestRows_PatternsDenyAndAllow` (`internal/shellguard/rows_integration_test.go:238-243`): literal paths beside a later/next-line/earlier expansion, `$` in single quotes, double-quoted variable path, expansion after a quoted literal. Correctly added as rows of the existing table, not new tests.
2. Reaped peer's EINVAL/ESRCH reads as an exited peer → `TestDaemon_PeerGone/ARequestFromAPeerThatExitedAndWasReapedIsRefused` (`internal/creelengine/peer_linux_test.go:95,125`). Reaches only the running kernel's errno, which is enough.
3. A persisted removed colour step (-3) resumes at the plugins step (run-state across upgrade) → partly: one new assertion checking only the `reloadStep` mapping (`internal/orchengine/watcher_test.go`, hunk at old line 1457). No test drives a restart from a -3 state that holds the old colour inject as its pending step, which is the case the mapping does not cover.
4. Reload starts at the plugins step after `/clear` and after a compaction → `TestWatcher_ClearCycleReloadsSkillsThenPointer`, `TestCompact_CycleReloadsPluginsThenPointerNamingTheNote`, `TestWatcher_AutoCompactionReloadsPluginsThenPointer`.
5. Startup sequencing surviving the colour removal (late first turn end, retry load turn before the prompt), partly asserted by the deleted `TestRunner_Start_TypesTheSegmentColorAfterStartup` → still pinned by `TestStartup_SkillLoadTurns` late-end rows (`internal/shuttleengine/startup_test.go:1825-1873,2027`).
6. Unknown guid refused before reed is touched (asserted by the deleted TypeColor test) → still pinned for the other session commands (e.g. `internal/shuttleengine/session_test.go:907,1010`).
7. A started driver run delivers its report → `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver` — now fails under the diff (see finding 3).

**Findings**

1. **MEDIUM | design | `internal/orchengine/watcher_test.go` (`TestWatcher_ReloadRestartRetypesOnlyTheUnconfirmedStep`)** — No test drives the upgrade path the diff adds: a state file at step -3 that still holds a pending colour inject. The new assertion only calls `reloadStepOf(State{ReloadStep: removedColorReloadStep})` and never restarts a watcher on such a state. Evidence: new lines at diff hunk `@@ -1457,6 +1426,9`; `recoverPending`/`stepOutcome` in `internal/orchengine/watcher.go` resend or adopt `Pending.Command` as persisted.
2. **LOW | design | `internal/orchengine/watcher_test.go` (same test)** — The -3 mapping check is a narrow assertion bolted onto one row of an unrelated restart table, gated on `step == ReloadStepPlugins`; it belongs as a row (`step: -3`) of `TestWatcher_ReloadReadsAnUnreadableStepAsThePointer`, which already tables persisted `ReloadStep` values (`watcher_test.go` around old line 1521).
3. **BLOCKING | consistency | `internal/loomcli/integration_driverbootstrap_test.go:51,55-75`** — The stub driver blocks on `IFS= read -r line` waiting for the `/color` line shuttle no longer types; it never writes its report, so the test fails. Evidence: handler reproduced; `lym gate test --tier 2` failure at `integration_driverbootstrap_test.go:196`. Same stale stub comment at `internal/loomcli/smoke_driverstrand_test.go:83` (stub only sleeps there, so that test does not break).
4. **MEDIUM | design | `internal/orchengine/watcher_test.go` `TestWatcher_RestartUnlandedInjectionResendsOnce` (hunk `@@ -1098,8 +1076,9`)** — Loosened check with no `Loosened-Check:` trailer in the range: the exact `len(calls)==sends+1 && calls[sends]==want` became "first call is want and want is not repeated", which admits any other extra calls. Fix: assert the exact tail (`[want]` or `[want, reloadPluginsCall]` by phase), as `TestWatcher_RestartLandedInjectionNoDuplicateSend` now does with `slices.Equal`.

Tool calls:
1. Grep of `internal/shuttleengine` tests for `LateEnds`/retry rows and unknown-guid refusals — to check whether the deleted colour/TypeColor tests held surviving behaviour.
2. Grep for `lateEnds` and the skill-load test functions — to locate the surviving startup test (`TestStartup_SkillLoadTurns`).

No throwaway repositories created.
