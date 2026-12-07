```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points and checked each goal point for the changes that build it.

**Decisions** (the record has a decision record alone and no `Added after Discussion` entries)
- G1: leave time spent waiting on a running gate call out of the session limit, or extend the limit while one is in progress.

**Changes → decision**
- C1, the request records the calling strand (`detachfront.go` writeNewRun, `detachRequest.Strand` in `detachrun.go`): G1. The reader needs it to match calls to a session.
- C2, the reader `CallWaitsIn` and `callSpan` with `TestCallWaitsIn` (`detachspans.go`, `detachspans_test.go`): G1.
- C3, the deadline exclusion (`shuttleengine/gatewaits.go`, the `observePause` concat in `wait.go`, the `Runner.gateWaits` field, the new `wait_test.go` row): G1.
- C4, the wiring (`loomcli/gatewaits.go` with `wiring.go:31`, and `webstercli/wiring.go:17`): G1.
- C5, the doc updates (`gatecli/doc.go`, `shuttleengine/doc.go`, the `Run.deadline` comment in `run.go`, the `observePause` comment in `wait.go`): forced by C1 and C3.
- C6, the `Runner` type comment collapsed to one line (`run.go`): forced, because C3's new field adds a line to a file on the file-length ratchet (`PATTERN-file-length`). The summary's "Design decisions" says so.

**Decision → changes**
- G1: built by C1–C4, but only in part (findings 1 and 2 below).

**Findings**

1. MEDIUM, scope, `internal/gatecli/detachspans.go:21-24`. G1 asks that time spent waiting on a running gate call be left out, but this exclusion covers only detached runs that the session's own strand started.
   - A session whose capped call joins a key's run that another strand started waits on a running gate call and still gets no span. The bound comment on `callSpan` and the summary's "Design decisions" both state this.
   - An uncapped call leaves no detach record, so it is not excluded either. That is a `--wait` call, or a call that `MayCap` or `CapByKeepWarm` leaves uncapped.
   - Evidence: `detachspans.go:55` matches `request.Strand != strand` only. `gatecore/detach.go:45` (`MayCap`) excludes a call with `Wait` set from the detached path.
   - The record holds no amendment that narrows G1.

2. LOW, scope, `internal/gatecli/cardfixer.go:143-146`. G1 is wired for the loom and hub Webster runners only.
   - The cold fixer's runner gets no `SetGateWaits`, although its sessions are told to run `lym gate test` calls. Evidence: `contracts/stencils/gatefix/gatefix-body-card.md:38-49`.
   - The standalone `lym burler` runner (`burlercli/wiring.go:143-149`) and batten's task runner (`battencli/wire.go:1385-1391`) are not wired either.
   - So these sessions still count their gate waits against their limit.
   - The summary's line that only loom and hub Webster sessions "make long gate calls" does not hold for the cold fixer.

No throwaway repositories were created.

Tool calls:
- Listed the stencil files that mention `lym gate test` and the fixer and gate stencils, because the manifest did not show whether unwired fixer sessions make gate calls.
- Grepped `gatefix-frame-cold.md` and `gatefix-body-card.md` for gate-call instructions, to confirm that cold fixer sessions run `lym gate test`.
