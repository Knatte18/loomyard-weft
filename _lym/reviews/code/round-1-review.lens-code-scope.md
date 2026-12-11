```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. Trace each change in the diff to the record's goal points, and list any decision no change builds.

**Decisions** (the record holds no `Added after Discussion` entries):
- **G1, tenting read fails closed.** With the hub's default layer turning the switch on, a load that fails on an upper layer still confines, or refuses the call naming the way forward. This covers both the gate's tenting check and `lym claude`.
- **G2, Go notices on a non-Go hub.** Print the trimpath line and the test-binaries line only where the hub's language row builds Go.

**Per change:**
- **C1:** `internal/claudecli/machine.go` `operatorLaunchInTenter` refuses on a failed `shuttleengine.LoadConfig`, with its doc comment and `internal/claudecli/doc.go`. Traces to G1, the `lym claude` half.
- **C2:** `internal/shuttleengine/tenter.go` lifts the way-forward text into `TentingUnreadable`, used by `CodeRunConfinement` and C1. Forced by C1, so both callers share one error text; behaviour unchanged.
- **C3:** `internal/claudecli/machine_test.go`, new test of C1's refusal. Forced by C1.
- **C4:** `testRequest.goNotices` (`internal/gatecli/cli.go`), set once in `runTest` (`run.go:124`), gating `report`'s started lines (`run.go:823`), `runTierCommands`' trimpath line (`tierrun.go:228`) and `runFarmAttempt`'s trimpath note (`farmattempt.go:593`). Traces to G2.
  - Red-first wires `runTiers: runTest` (`redfirst.go:272,281`, `redfirstcheckout.go:69`), and `RunGate` calls `runTest`, so those routes take the flag from the config too.
- **C5:** doc comments in `gatecli/doc.go`, `gateslot/doc.go`, `gateslot/language.go`, `langtable/langtable.go`, `loomcli/hardenwiring.go`, `run.go` and `tierrun.go`. Forced by C4: the old text said every tier run prints a started line.
- **C6:** `goNotices: true` in `copies_test.go` and `farmattempt_test.go`, plus the dotnet-hub absence assertions in `test_integration_test.go`. Forced by C4.

**Per decision:**
- **G1, gate half:** no change builds it, and none is needed. The pre-diff `CodeRunConfinement` already returned an error on a load failure, and `gatecli/tenting.go:40` `codeRunConfinement`, which `resolveConfinement` calls, turns that error into a refusal. The diff's old lines in `tenter.go` show this. Met by existing code, so no finding.
- **G1, `lym claude` half:** built by C1, with C2 and C3.
- **G2:** built by C4, with C5 and C6. Both lines are covered.

**Findings**

1. **MEDIUM, scope.** `internal/claudecli/machine.go:328-331`: the refusal is wider than G1 licenses.
   - G1 asks for confinement or a refusal when the hub's default layer turns the switch on.
   - C1 refuses on any failed load, including one where the default layer leaves the switch off.
   - Before the diff that case started the session after a warning. That was correct with the switch off, and G1 asks for no change there.
   - The summary's design decision says the default layer cannot be read on its own once the stack fails. That is the writer's claim, not a recorded ruling.
   - Evidence: the G1 point in `_lym/discussion/decision-record.md`, `## Goal`, What to build of "Tenting read fails closed"; the `machine.go` hunk in the diff (old lines show `warnOperatorUnconfined` and `return launch, nil`); the "Design decisions" first bullet of `_lym/landing/summary.md`.
   - Fix: refuse only when the hub's default layer, read alone, turns the switch on, or when that layer itself cannot be read; otherwise keep the old warn-and-start. If that cannot be done, defer to the parent for a ruling that accepts the wider refusal.

No other change lacks a trace, and no goal point is left unbuilt. The commits carry no `Pattern-Departure:` trailer.

Tool calls: none. Every file and line above was already in the inherited context. I created no throwaway repository.
