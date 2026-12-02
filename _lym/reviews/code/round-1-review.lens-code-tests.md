```yaml
lens: code-tests
outcome: reported
```

**Per behaviour, the test that pins it**

1. `killTree` builds the recorded kill (binary name, pid, dir, filter, `HeldMB`, slice pressure) — `TestMemoryGuard`'s new `wantKills` rows, compared whole with `slices.Equal` (`internal/gaterun/memoryguard_test.go`), covering over-cap, spawning-tree, undescribable-binary (empty dir/filter), pressure and slice-pressure rows. Literal expected values; not tautological. Replacing the `pressureKills` count with a full kill compare tightens the check.
2. `Stops.SlicePressureOnly` reads `Killed.SlicePressure` — `TestStops` (`internal/gaterun/stops_test.go`), the `pressure` row now sets the moved field.
3. `finishTierRun` copies `stops.GuardKills` into `record.GuardKills` — `TestRunTierMemoryGuard` (`internal/gatecli/tierrun_test.go:491`, record equals `{wantKill}`; `:482`, no kill recorded when none). Local path only.
4. `farmserve.wireResult` maps the kill onto `farmwire.GuardKill` — `TestRunnerMode` "AMemoryGuardKill" (`internal/farmserve/runner_integration_linux_test.go:419`) checks `Binary` only; a dropped or swapped `PID`, `Dir`, `Filter`, `HeldMB` or `SlicePressure` would not fail it.
5. JSON names of the new `farmwire.GuardKill` fields — `TestDecodePairing` (`internal/farmwire/pairing_test.go:193`).
6. Caller-side conversion `farmwire.GuardKill` → `gaterun.GuardKill.Killed` in `runFarmAttempt` (`internal/gatecli/farmattempt.go:361-364`) — **none**; no gatecli test builds a `farmwire.RunResult` carrying guard kills.
7. `gateslot.RunRecord`'s `guard_kills` key and `gateslot.GuardKill` tags/`omitempty` choices (`internal/gateslot/runlog.go:134`, `:22-33`) — **none**; no gateslot or gatecli test names `guard_kills` or `held_mb`.
8. `gatecli/doc.go` prose — exempt.

**Findings**

- **LOW · design · `internal/gatecli/farmattempt.go:361`** — The farm kill's wire-to-record conversion is untested: a dropped or crossed field (e.g. `PID`/`HeldMB`) would put a wrong entry in the caller's record with no test failing. `TestRunTierMemoryGuard` drives only local kills; `TestRunnerMode` checks only the farm's `Binary`. Evidence: grep found no `GuardKills` in gatecli tests besides `tierrun_test.go:482-492`. The rubric's test-economy rule may rule this out (a study record is not run state, never broke before); reported for the handler to weigh.
- **LOW · design · `internal/farmserve/runner_integration_linux_test.go:419`** — The farm-side `wireResult` mapping is pinned only by `Binary`; the other five fields could be dropped with the test passing. Evidence: `internal/farmserve/runner.go:230-233` vs the test line 419. Same rubric caveat.
- **NIT · consistency · `internal/gateslot/runlog.go:134`** — No test pins the record's JSON key `guard_kills` or the `GuardKill` tag names a study reads; `farmwire`'s own names are pinned by `TestDecodePairing` but the record's are not. The rubric does not require a test here since none is critical.

No loosened assertion, duplicate test or tautological test found.

No throwaway repositories created.

Tool calls:
1. Grepped gatecli and gateslot tests for `GuardKills`, `guard_kills`, `held_mb` and `farmwire.RunResult{` — context did not show whether any test drives the farm conversion or pins the record key.
