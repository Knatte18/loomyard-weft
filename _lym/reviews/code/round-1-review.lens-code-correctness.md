```yaml
lens: code-correctness
outcome: reported
```

**List — each function or branch, the case run, correct or not**

- `gaterun.memoryGuard.killTree` (`internal/gaterun/memoryguard.go:328-351`): case — over-cap tree, `binary.Path=/tmp/go-build/pkg.test`, `held=5000<<20`, describe fails. `name="pkg.test"`, `Dir=""`, `Filter=""`, `HeldMB=5000`, identical to the `held_mb` `logger.Warn` logs (`kill.tree.held>>20`); the printed line gets the same `name`, `PID`, `dir`, `filter` as the record. Kill failures still go to Debug and the record entry is returned. Correct.
- `gaterun.Stops.SlicePressureOnly` (`internal/gaterun/stops.go:35-45`): case — nil kills → false; one kill `Killed.SlicePressure=true` → true; one true and one false → false. Reads the moved field. Correct.
- `gatecli.finishTierRun` record copy (`internal/gatecli/tierrun.go:476-478`): case — empty `stops.GuardKills` → `record.GuardKills` stays nil, so `omitempty` drops the key; two kills → copied in order. Every caller hands a fresh `stops` (local via `runInvocations`, which returns only the stopping step's stops, `tierrun.go:788-789`; farm via `farmattempt.go:360`); the rerun is a new `runTier` call, so its record does not repeat the first run's kills. Correct.
- `gatecli.runFarmAttempt` wire-to-record conversion (`internal/gatecli/farmattempt.go:361-364`): case — every `farmwire.GuardKill` field maps across; from an older farm only `Line` and `SlicePressure` arrive, so the entry has `Binary=""`, `PID=0`, `HeldMB=0` and still records that a kill happened; `SlicePressureOnly` still works. Correct.
- `gatecli.runFarmAttempt` finished result with `LowFreeSpace` or `Refusal` (`farmattempt.go:341-344`, `357-358`): routed to `noVerdictResult`, which drops `result.GuardKills`. Not correct — finding 1.
- `farmserve.wireResult` (`internal/farmserve/runner.go:227-238`): every `Killed` field maps to the wire, `HeldMB` and `SlicePressure` included; nil kills → nil as before. Correct.
- `gateslot.GuardKill` JSON (`internal/gateslot/runlog.go:165-178`): zero entry → `{"binary":"","pid":0,"held_mb":0}`; an older reader ignores the unknown `guard_kills` key (no `DisallowUnknownFields` in gateslot). Correct.

**Findings**

1. **LOW · design · `internal/gatecli/farmattempt.go:357-358` (`noVerdictResult`, `farmattempt.go:391-410`)** — A farm run that finished with a guard kill but reported low free space gets a record with no `guard_kills`, contradicting the new `doc.go:81` claim that every tier run's record lists the guard's kills. Evidence: `internal/farmserve/runsession.go:177` sets `result.LowFreeSpace = low` on a result whose `GuardKills` the runner already filled; `farmattempt.go:341-342` routes `finished && result.LowFreeSpace` to `noVerdictResult`, which builds its `RunRecord` without kills. Fix: pass `result.GuardKills` (converted) into the no-verdict record, or narrow the doc's claim to runs that judged code.

No throwaway repositories created.

Tool calls:
1. grep of `internal/gaterun/memoryguard.go` for the `held` type and `internal/farmserve` for where `LowFreeSpace` is set — context lacked the tree struct's types and the farm's low-space site.
2. sed of `internal/farmserve/runsession.go:160-185` — to confirm a finished result carries guard kills alongside `LowFreeSpace`.
