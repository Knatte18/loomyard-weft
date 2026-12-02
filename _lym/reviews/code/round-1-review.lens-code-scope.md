```yaml
lens: code-scope
outcome: reported
```

**Decisions (goal points of the board entry's Idea; the record holds no `Added after Discussion` entries)**

- **G1** — each gate run record says whether the memory guard killed the run.
- **G2** — the record says which process the guard killed.
- **G3** — a study or report reads real kills from the record rather than counting log lines.

**Changes → decision**

- **C1** `gateslot.RunRecord.GuardKills` + new `gateslot.GuardKill` type (`internal/gateslot/runlog.go:131-134`, `164-178`) → G1, G2, G3.
- **C2** `gaterun.GuardKill` holds the record's kill as `Killed`; `killTree` fills it from the facts it already logs (`internal/gaterun/memoryguard.go:114-118`, `344-350`) → G2. `HeldMB` and `SlicePressure` go beyond "which process", but they are the log line's facts, which G3 replaces reading, so they trace to G3.
- **C3** `Stops.SlicePressureOnly` reads the moved flag (`internal/gaterun/stops.go:40`) → forced by C2.
- **C4** `finishTierRun` copies each kill into the record (`internal/gatecli/tierrun.go:476-478`) → G1, for local runs, farm runs that reach a verdict, and reruns.
- **C5** `farmwire.GuardKill` gains fields (`runmessages.go`), `farmserve` sends them (`wireResult`), the `gatecli` farm attempt reads them back (`farmattempt.go:361-364`) → G1, G2 for farm runs.
- **C6** `gatecli` package doc describes `guard_kills` (`internal/gatecli/doc.go:81-83`) → forced by C4.
- **C7** test edits: `memoryguard_test.go`, `stops_test.go` forced by C2; `tierrun_test.go` forced by C4; `pairing_test.go`, `runner_integration_linux_test.go` forced by C5.

**Decision → changes**

- **G1** — C1, C4, C5; not built on the farm no-verdict path (finding 1).
- **G2** — C1, C2, C5.
- **G3** — C1, C2, via the record's fields.

No change traces to nothing, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

1. **LOW · scope · `internal/gatecli/farmattempt.go:340-358`** — A farm attempt that finishes with `result.LowFreeSpace` is recorded through `noVerdictResult`, which drops `result.GuardKills`; only the `finished` default branch converts the wire kills into `stops` and reaches `finishTierRun`. When a farm guard kill coincides with low free space, the attempt's own record (kept even though a local rerun follows, `farmroute.go:124`) omits the kill, against G1 ("each gate run record") and the new doc claim "Every tier run's record lists the memory guard's kills" (`internal/gatecli/doc.go:81`). Evidence: `farmattempt.go:341-342`, `356-371`; `noVerdictResult` at `farmattempt.go:391-410` builds the record with no `GuardKills`. Fix: copy the wire kills into the no-verdict record too, or narrow the doc's claim to runs with a verdict.

Tool calls: none. Throwaway repositories created: none.
