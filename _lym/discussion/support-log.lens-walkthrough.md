```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I traced each decision's mechanism end to end against the code.

**Findings**

1. **MEDIUM, D6: the tier2 premise is false.** D6 adds `tier2` to the redundancy tags because `internal/gatecli` "holds a `tier2` test in `internal/gatecli/scope_test.go`".
   - Evidence: every `tiergate.Require` call in that file is `(t, 0)`. The `tiergate.Require(t, 2)` text sits inside a string literal, a fixture source the test writes out.
   - The per-file scan found no `tier2` test anywhere in `internal/gatecli`. The `tier2` tag selects nothing, and the stated reason misleads the plan.
   - Fix: drop the clause and use `-tags tier0,tier1`.

2. **MEDIUM, D3: deleting `strandrig_test.go` rests on the wrong rig.** D3 says the file's one test goes "since every flow over the rig proves it wired".
   - Evidence: `newStrandRig` is production code in `internal/gatecli/cardfixer.go`, called from two places there. It is not the test rig D3 builds. `internal/gatecli/strandrig_test.go` is the only test that calls it directly.
   - `cardfixer_test.go`'s tests (`TestHandsOff`, `TestRenderEarlierCommits`, `TestRunWithFixer`) use their own `fixerRig`. The record does not say whether any of them reaches `newStrandRig`.
   - Walking D3: the shared `rig_test.go` never calls `newStrandRig`, so the rationale's end state, "the wiring is proven by flows", is not shown.
   - Fix: name the kept test that reaches `newStrandRig`, or keep the test as a row of the cardfixer test.

3. **MEDIUM, D7: no proof the measurement reaches the package.** D7 names the call and the `latest` entry, but no evidence that the call measured `internal/gatecli` rather than a cached or partial run. The rubric flags this as "a prescribed measurement with no proof it reaches the changed path".
   - The shuttle peer's record needed a parent `Added after Discussion` entry for this exact gap (its F2). It used the call's `tier_runs` entries and a `latest.measured` time that matches the run's start.
   - Walking D7: a whole-package call without `--gate` runs the `//lym:only finalize` farm rigs. A pass is possible, but nothing ties the `latest` entry read afterwards to that call.
   - Fix: add the shuttle record's evidence, the `tier_runs` entry with `call_id`, tier 1 and the host, plus the `measured` time matching that run's start, and add it to D7's acceptance criterion.

4. **LOW, D5 and its acceptance criterion: the SSH-user refusal test is unnamed.** D5 keeps "a test holding the rule" that `PATTERN-gate-farm` names, and an acceptance criterion requires "the `gatecli` test of the SSH-user refusal" to remain.
   - Evidence: farm-user destinations appear only in `internal/gatecli/farmchoice_test.go` and `farmpeerlink_integration_linux_test.go`. D4 folds the `TestPlace*` tests of the first and D2 turns the second's subtests into rows.
   - Walking it: the test D5 keeps may be one D4 folds away. A reviewer cannot check a criterion that names no test.
   - Fix: name the test, or the row that holds the refusal after the fold.

5. **LOW, D2: the farm fallback bound leaves a mapping untabled.** The gatecli fallback code switches on `farmcore.Bar*` values (`farmcore.RunBar` and the `BarNoPeer`/`BarNoListen` cases in `farmroute.go`). D2's bound bars `gatecore` from importing `lymnet`.
   - Walking a fallback row: gatecli reads `farmcore.RunBar`, gets a `farmcore` bar, translates it into a gatecore fact, and gatecore decides.
   - The bar-to-cause translation stays in gatecli. It is neither in `farmcore`'s table nor in the new gatecore table, so only the scripted flow covers it.
   - Fix: say the translation is a row of an existing gatecli table such as the `choosePeerFarm` or `farmRerunCause` table, or let the move keep the cause mapping in a gatecli pure helper with rows.

**Walkthrough list**

- **D1** (reportengine fold only; case: cost tests folded): purpose met. The builders are pure over `Reader`.
- **D2** (case: a `TestFallbacksOverAScriptedFarm` row moved to gatecore): met with a gap, see finding 5.
- **D3** (case: `strandrig_test.go` deleted): not shown, see finding 2. The farm rig building on `rig_test.go` is met, since a Linux-only file can use an untagged support file.
- **D4** (case: `exitcode_integration_test.go` becoming a step of the live flow): met. The subtests count toward the package's test count, but the total still falls.
- **D5** (case: SSH-user refusal kept): unverifiable, see finding 4.
- **D6** (case: redundancy run on gatecli): wrong premise, see finding 1. Most gatecli tier1 tests reference `lymbin` and land in the "no coverage" list, which D6's hand-judging clause covers. Met there.
- **D7** (case: gatecli before/after tier1 call): evidence missing, see finding 3. Reportengine's "none" is correct, since it holds no tier1 test.
- **D8** (case: a comment naming `newStrandRig`'s test): met.

**Tool calls**

- Bash grep for the `newStrandRig` definition, the `tiergate` lines in `scope_test.go`, the farm-user tests and gatecore's imports. My context lacked where the strand rig is defined and what tier `scope_test.go` really names.
- Bash grep of the farm-user rows in `farmchoice_test.go`, the cardfixer test names and the `farmcore` use in `farmroute.go`. My context lacked which test holds the SSH refusal and what the fallback code is handed.
