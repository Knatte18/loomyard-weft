```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change in the diff forces outside its own lines, and whether the diff covers it.

**Per change, the set found:**

1. **`Spec.OutsideTenter`, a new field in `spec.go`.**
   - Covered: it is set by `orchcli/start.go` `orchSpec`, the only setter. `start_test.go` asserts it.
   - Covered: the field is read by `specConfined`, which `prepareLaunch`, `checkResume` and `relaunchForReprompt` call. `accountrelaunch.go:310` reaches it through `prepareLaunch`.
   - Not affected: `OpenSpec` (`open.go:208`) has no such field, so no caller of `Open` can set it.
   - Not covered: the strand broker's mirror `strandbroker.Spec` (`request.go`) and `specOf` (`client.go:154-210`) do not carry the new field. The broker's rule in `strandbroker/doc.go:25-26` says a Spec holds the fields a request may not set too, "so a request that sets one is seen and refused instead of dropped as an unknown key". A brokered start that sets `OutsideTenter` is dropped silently instead of refused.
2. **`RunState.OutsideTenter`, a new `outsideTenter` key in `rundir.go` and `run.go`.**
   - Covered: its readers are `TentingChanged`, `restartOnTentingChange` and `strandKeptOutsideTenter`, and their tests gained rows.
   - Covered: `PATTERN-tolerant-records`. The key is `omitempty`, and an older reader ignores it.
3. **Revival kept outside tenter (`reviveRecordingTented`).**
   - Covered: the doc comment of `tenter.go` `RevivalWrap` (the "four cases") and `TestRevivalLine`.
   - Not covered: the package doc's revival paragraph in `shuttleengine/doc.go:164` still says without exception "While tenting is on, the whole replayed line runs inside tenter."
4. **A switch change no longer moves the orch (`TentingChanged`, `restartOnTentingChange`).**
   - Covered: the `TentingChanged` doc comment and `TestRunner_TentingChanged`.
   - Not covered: two docs still describe the orch's watcher restarting the orch's session into or out of tenter. Under this diff, an orch started by this binary never moves.
     - `docs/overview.md:857-858`: "a waiting run, and the orch's watcher for the orch's session, resume a session that runs inside tenter where a launch now would not, or the other way".
     - `internal/orchengine/doc.go:269-273`: "It calls OrchRestart.Resume when the orch's session runs inside tenter where a launch now would not, or the other way", followed by text on a move into tenter.
5. **The orch runs unconfined, stated in `docs/overview.md:810-812`, `orchcli/doc.go` and `shuttleengine/doc.go:49-50`.**
   - Covered: `pattern/PATTERN-agent-addressing.md:27,33` and `creelengine/doc.go:77,101` already state that the orch starts outside tenter. The diff makes them true and needs no edit there.
6. **Struct-literal realignment in `run.go` and `start.go`.** This is gofmt-forced once the blank line goes. Nothing else is affected.
7. **Commit message and PATTERN.** The commit carries a `Root-Cause:` trailer and no `Pattern-Departure:` is needed. No PATTERN changes are declared, so none are due.

**Findings:**

- **LOW, consistency, `internal/shuttleengine/doc.go:164`.** The package doc's revival paragraph still says every replayed line runs inside tenter while tenting is on. A strand whose run record keeps it outside tenter is now replayed unwrapped. Evidence: `shuttleengine/doc.go:164` and `tenter.go` `reviveRecordingTented`/`strandKeptOutsideTenter` (383-385, 428-431).
- **LOW, consistency, `docs/overview.md:857-858` and `internal/orchengine/doc.go:269-273`.** Both still describe the orch's watcher resuming the orch's session into or out of tenter on a switch change. With `OutsideTenter` in the orch's record, `TentingChanged` never reports a change for the orch. Evidence: `tentingrestart.go:71` (`want := tenterPath != "" && !state.OutsideTenter`) and `orchcli/start.go:234`.
- **LOW, design, `internal/strandbroker/request.go` (`Spec`) and `client.go:154` (`specOf`).** The new shuttle `Spec.OutsideTenter` is not carried in the broker's `Spec`, so a tented caller that sets it has the flag dropped silently. The broker's rule is that it holds the fields a request may not set as well, so such a request is refused. Evidence: `strandbroker/doc.go:25-26`, and `client.go:194` carries `ForkSubagents` but has no `OutsideTenter` line.

I created no throwaway repositories.

Tool calls:
1. A grep of docs, `pattern/`, `PATTERN.md` and package docs for statements about the orch and tenter. My context held no doc readers of the changed behaviour.
2. Read `shuttleengine/doc.go:160-190`, `orchengine/doc.go:262-276`, `docs/overview.md:852-862`, and grepped the callers of `TentingChanged`. These passages and callers surfaced in call 1 and were not in my context.
