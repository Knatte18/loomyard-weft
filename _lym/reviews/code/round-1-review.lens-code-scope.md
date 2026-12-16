```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the board entry's goal points and each goal point to the changes that build it.

**Decisions.** The answer key is a decision record alone, and it has no `Added after Discussion` entries.
- G1: a piecer may pause, hold, resume and revive the one run it was started for, and no other.
- G2: the tender check reads the run from the piecer's own records, never from the caller's word.
- G3: every other caller keeps the reach it has today.

**Per change**

| Change | Where | Traces to |
| --- | --- | --- |
| A piecer is read as its own caller kind and reaches only its run; any other call gets its own refusal | `internal/tendercli/cli.go`: `caller.piecer`, `callerOf`, `refuseOutsideOwnReach`, `refuseCaller` | G1 |
| The run is looked up by strand name in the state record of the dobby that started the piecer | `refuseCallerIn`, `dobbyengine.PiecerRun`, `hubgeom.DobbyStatePath` | G2 |
| The piecer's strand name is recorded at start | `PiecerState.Strand`, `startPiecer` calling `StartNamed` | G2 |
| `TriageAgentShuttle` becomes the shared `NamedAgentShuttle` | `tidy.go`, `triageagent.go`, `PiecerDeps.Shuttle` | Forced by G2: the piecer is the second user of the named start. The triage agent behaves as before. |
| `namedDobbyBeamDir` is split out of `TriageRecordPath` | `internal/hubgeom/dobbygeom.go` | Forced by G2: second call site. `TriageRecordPath` returns the same path. |
| Package docs and doc comments | `internal/tendercli/doc.go`, `internal/dobbyengine/doc.go` | Forced by G1 and G2 |
| Tests | `cli_test.go`, `piecer_test.go` | Forced by G1 and G2 |
| Study preamble and index entry | `docs/research/stall-watch-holes.md`, `docs/research/README.md` | Forced by `PATTERN-research-preamble`, since the change acts on cause 5 |

No change traces to nothing. The range has no `Pattern-Departure:` trailer, and none is needed for scope.

**Per decision**
- G1: built by the `cli.go` reach change, bar the gap in finding 1.
- G2: built by `Strand`, `PiecerRun`, `DobbyStatePath` and `refuseCallerIn`. The slug argument is only compared with the recorded run and never selects it.
- G3: built by leaving the agent, beam-orch, orch and external branches unchanged. `refuseReapCaller` still refuses a piecer, because `agent` stays true for it.

**Findings**

1. **LOW, `scope`, `internal/tendercli/cli.go:96`**
   - **Summary:** G1's "and no other" does not hold on a sandbox hub. `refuseCaller` falls through to the sandbox check for a piecer as for any agent, so a beam dobby's piecer can still pause, resume or revive any pair, or the whole hub, on a hub its own hub lists in `creel.sandbox_hubs`.
   - **Evidence:**
     - `internal/tendercli/cli.go:96-106` asks `sandbox()` after any refusal and returns nil when it permits.
     - `sandboxhub.Permits` accepts any strand name that carries a slug and whose hub lists the target, so `ly:<beam>:piecer` passes. A prime piecer, `ly:piecer`, has no slug and does not.
     - `internal/tendercli/doc.go:17` says a piecer may act on "only the one run it was started for". The sandbox exception later in the same section is worded for any run session and does not say whether it covers a piecer.
   - **Weight:** this reach existed before the diff, and no prompt tells a piecer to use it, so it is a leftover and not a regression.
   - **Fix:** in `refuseCaller`, return the refusal before the sandbox check when `c.piecer` is true, and say in `doc.go` that the sandbox exception does not cover a piecer.

**Outside my lens:** `docs/overview.md:1190-1192` still lists the caller rules without the piecer's reach. That belongs to code-affected-set.

Tool calls: none. No throwaway repository was created.
