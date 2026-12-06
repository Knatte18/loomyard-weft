```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision record's Goal points and its added entry.

**Decisions**
- **G1.** `lym beam start` from a host shell, with the switch on, starts the area as `lym area start` does and boots the hub through the supervisor.
- **G2.** `lym config area` is exempt from the area guard from a host shell, through `IsExemptCommand`.
- **G3.** When `areaBoot` finds an area file with the switch off, it logs a warning through `internal/logger` naming the file and `lym config area --set enabled=true`.
- **A1.** The added entry from the parent on 2026-12-06:
  - (1) beam start is exempt from the guard, runs area start's code, and hands off before any hub read;
  - (2) a supervisor verb `beam-start` starts the run detached and answers with its pid at once, its output going to a file under the hub's area directory;
  - (3) the host waits for that pid, at most one wake a second, then prints the envelope and exits with its result.

**Changes, each traced**
- **C1. Guard exemption mechanism.** Covers `exemptInvocation` and `exemptInvocations` with the `firstArg` rule in `guard.go`, the new `args` parameter on `IsExemptCommand` and `RootCheck`, and both callers in `cmd/lym/main.go` (`checkAreaHub` and the root `PersistentPreRunE`). Traces to G2 (the `config` and `area` entry) and A1(1) (the `beam start` entry).
- **C2. Host path.** Covers `internal/areacli/beamstart.go` (`BeamStartFromHost`, `beamStartInArea`, `awaitProcessEnd`, `relayEnvelope`) and its wiring in `internal/beamcli/cli.go` RunE and Long. Traces to G1, A1(1) and A1(3).
- **C3. Supervisor verb.** Covers:
  - in `protocol.go`: `VerbBeamStart`, the `servedVerbs` entry, `BeamStartAll`, `Answer.PID` and `StartRequest.Output`;
  - in `supervisor.go`: `beamStart` and `beamStartArgv`;
  - the output file in `launcher_linux.go` `startProcess`;
  - `BeamStartOutput` in `file.go`.

  Traces to A1(2).
- **C4. Warning.** Covers `warnUnusedAreaFile` and the `areaBoot` switch rework in `internal/hubgeom/areaboot.go`. Traces to G3.
- **C5. Reworded `refuseBootOutsideArea`.** The way forward now names `lym beam start`, then `lym reed attach`. Forced by G1: the old text named the two-verb route G1 replaces.
- **C6. Docs.** Covers `docs/overview.md` and the doc comments in `areacli/doc.go`, `areaengine/doc.go`, `beamcli/doc.go` and `hubgeom/doc.go`. Forced by C1 to C4, which make these descriptions stale.
- **C7. Tests.**
  - `cli_test.go` `TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub` traces to G2.
  - `area_test.go` `ABeamStartFromAHostShellRelaysTheRunInsideTheArea` traces to G1 and A1.
  - The reworded comment in `area_test.go` `AHubRunningOutsideItsAreaNeedsAStop` is forced by G2: the old comment said a host verb refuses.
  - `supervisor_test.go` `TestBeamStartArgv` and the `export_test.go` `BeamStartArgv` export trace to A1(2).
  - The new `daemonwakeups_test.go` list entry for `beamstart.go` is forced by the wait in A1(3) and `PATTERN-daemon-wakeups`.

**Decisions, each built by**
- G1: C2, C3, C5 and C7.
- G2: C1 and C7.
- G3: C4.
- A1(1): C1 and C2.
- A1(2): C3.
- A1(3): C2 (`awaitProcessEnd` polls from 1s, doubling to 4s, so it never wakes more than once a second; `relayEnvelope`).

**Findings**

None in this lens. Every change traces to a decision or is forced by a traced change. Every decision is built by at least one change. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

One thing outside this lens, noted for the affected-set lens and the handler: the way forward in `refuseBootWithoutAreaFile` at `internal/hubgeom/areaboot.go:137` still names `lym area start` and `lym reed attach`. The diff did not change it, and the route still works.

No throwaway repository created. Tool calls: none.
