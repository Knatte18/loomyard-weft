```yaml
lens: interactions
outcome: reported
```

The record holds on most pairs. I found two MEDIUM breaks and three LOW ones, each about what happens to the tests the record itself names.

**Findings**

1. **MEDIUM — D4 and D5, `shedengine` tier1 takeover tests: D4's single flow contradicts D5's three kept names.**
   - D4 asks for "one takeover flow over a real hub".
   - D5 keeps three of the five tests in `internal/shedengine/takeoverrun_integration_test.go` as tests in their own right: `TestRejectedRecordsPush_ReadsTheTakeover`, `TestReturnToPreviousTransition` and `TestTakeOverRun_KeepsTheStatusFileBytes`. It also says "tests folded into them become their rows".
   - D4 read alone collapses all five into one new flow, which would drop names that `pattern/PATTERN-run-fsm.md` cites. D5 read alone gives three kept tests plus folded rows, which is not "one flow".
   - The file holds exactly these five tests: the three above, plus `TestOriginParentRunStatus_ReadsTheTakeover` and `TestUpstreamRunUnfinished`.
   - D6 uses the same tests as its main lever on git calls, so the plan writer cannot tell how far the 3034 calls must fall.
   - Fix: D4 should say the takeover tier1 coverage is the two `PATTERN-run-fsm`-cited tests plus the status-bytes guard, with `TestOriginParentRunStatus_ReadsTheTakeover` and `TestUpstreamRunUnfinished` folded in as their rows. "One takeover flow" should go.

2. **MEDIUM — D2 and D4 against D5, `shedverbs` step envelope: the record never says where the envelope checks live after the cut.**
   - D2 moves the step envelope's kind, refusal, busy and transient mapping into a pure function with a table.
   - D4 folds `run`, `step`, `status`, `pause` and `goto` into "one table … against a seeded status file".
   - D5 keeps the envelope checks in `internal/shedverbs/step_test.go` (full envelope) and `internal/shedverbs/steprecord_test.go` (short ones), because `pattern/PATTERN-shed-driver.md` names those files as the enforcers.
   - If the D2 table or the D4 verb table goes in a new file, as D2's "new file" pattern suggests, `step_test.go` can be left without the closed full-envelope check. The pattern line would then be false, and D8 cannot repair it because it may not edit the entry line.
   - Fix: D5 or D4 should require the envelope key-set checks to stay in those two files, and require any verb table that asserts envelopes to sit in `step_test.go`.

3. **LOW — D6 against the D4 tier1 additions and the cost baseline: D6 bounds only counts, but the gate also judges CPU time.**
   - D6 bounds `tier1` git calls and processes. Its acceptance criterion forbids any `lym gate baseline raise`.
   - The cost baseline also judges CPU time per tier, and D4 adds new `tier0` flows. Example: the `shedadapters` Bouncer flows over a temp dir on top of rows.
   - If a package's CPU time passed `gate.package_cpu_factor`, the only way out is the raise D6 forbids. The record has no answer for that case.
   - Since tests mostly shrink, this is unlikely.
   - Fix: D6 should state that CPU time is bounded the same way, so the gate's CPU check is the bound and a breach is fixed by trimming flows.

4. **LOW — D5's keep list against D4's `shedverbs` waiter flow and D2's waiter rule move.**
   - The kept driver-beat case is the first subtest of `TestUntilStop_SecondWaiterAdoptsTheLiveLoop`.
   - D2 moves the waiter's stop judgement out, and D4 replaces the waiter tests with "one waiter flow".
   - Neither says the beat assertion survives into the new flow. D5 keeps "the case" but not where it lives.
   - `dobby-pass-wave-followup-a0c69b` will look for it.
   - Fix: name the waiter flow as the beat case's home.

5. **LOW — D1's acceptance criterion against D1's own text for `shedrecipe` and `sheddriver`.**
   - The criterion needs every package to have strictly fewer test lines and top-level tests.
   - D1 says both packages need "few or no rule moves". `sheddriver`'s settle table already sits in one big test.
   - A pure fold of `sheddriver` can still cut lines but may leave its count of top-level tests unchanged.
   - Fix: hold the strict "fewer" to test lines, and allow "not more" for the count in those two packages.

**Pairs checked**
- D1 with D2 (`shedrecipe` and `sheddriver` need few rule moves): held.
- D1's criterion with D1 (strictly fewer for every package): broken, low (finding 5).
- D2 ratchet lowering with `PATTERN-file-length`: held.
- D2 moved rules with `PATTERN-test-only-code` (production calls each function): held.
- D2 with D4 (the flows pass over the moved rules): held.
- D2 and D4 with D5 (step envelope enforcer files): broken (finding 2).
- D2 and D4 with D5 (beat case): weak (finding 4).
- D3 with Scope Out (`shedfake` used but not edited): held.
- D4 tier1 additions with D6 counts (folding lowers git calls): held.
- D4 with D5 (takeover tests): broken (finding 1).
- D4 with D5 (loop process-tree cases folded into one table, still kept): held.
- D5's kept failed-write re-exec tests with D6's process count (unchanged): held.
- D5 deleting lower-package rechecks with D5 keeping `TestRun_ExternalWriteSurvivesPersist` (a shed guard, not `internal/state`'s): held.
- D6 with the baseline CPU check: gap, low (finding 3).
- D6 with D7 (the after figures are D6's measure): held.
- D7's whole-package tier1 call with the run's refusal limits (tier1 is not the tmux tier, and the packages are named): held.
- D8 with D5 (`PATTERN-run-fsm` and `PATTERN-shed-driver` names kept): held, given findings 1 and 2.
- Open risk on `dobby-pass-wave-followup-a0c69b` with D2's waiter move (that task depends on this one): held.

**Tool calls**
- Read lines 95–110 of `pattern/PATTERN-shed-driver.md`: my context lacked the exact wording of the envelope-enforcer lines, which finding 2 rests on.
- Listed the test functions in `internal/shedengine/takeoverrun_integration_test.go`: my context had only the exploration subagent's summary of the five takeover tests, and finding 1 needed the names.
