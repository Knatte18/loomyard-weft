```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked each pair of decisions that act on the same state, and each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D3 (the ceiling feeds the touched-package re-run): held.
- D1 × D4 (the finding says an exemption applies but never names its key): held.
- D1 × D5 (a load-ignored entry at or under the default vs the droppable notice): held.
- D1 × D6 (seeded list vs load refusals and the ignored-entry warning): held.
- D2 × D3 (cached and unmeasured packages, summing over commands vs the re-run's one narrowed command, failed or killed): **broken**. A test that fails in the re-run has no stated verdict (F3).
- D2 × D5 (cached, carried and unmeasured packages are never droppable): held.
- D2 × D3 (`--copies` calls): held.
- D3 × D4 (whose measurement counts, the slowest tests, the tier rerun ordering): held for a budget-only result. **Broken** for a result that also holds a test failure (F1).
- D3 × D5 (a touched exempt package at Finalize; one untouched measurement under the default): held, since load only slows a package down.
- D4 × D4's own rationale (a mixed result goes to a cold fixer): **broken** (F2).
- D5 × D6 × D3's selection (both assume the `finalize` key runs whole): **broken** (F4).
- D3 × Constraint `PATTERN-gate-slot` (the re-run runs in the held slots and adds no holder, yet is routed to the farm or local): **broken** (F5).
- D6 × D1's window bound: held.
- Acceptance criteria 1–8 vs D1–D6: held as written. No criterion covers the paths in F1 or F3.

**Findings**

F1 — MEDIUM, design. Location: `_lym/discussion/decision-record.md` D4, its Bound line ("a result that also holds a test failure takes the existing path").
- **Summary:** on a result that holds a budget finding and a test failure, the existing landing flaky rerun runs only the failed tests. When they pass, it returns that pass, so the budget failure disappears without being judged.
- **Escape path:** `rerunTestFailure` replaces the command with `FailedTestsCall` when the log names failed tests. On a pass it calls `onFlakyPass` and returns the second result, which no longer carries the budget finding.
- **Judged twice:** Webster's end gate reruns the whole verify on any failure that is neither timed out nor unjudged. That second call runs a fresh D3 measure-and-re-run, so a mixed result gets its D3 measurement re-judged outside D3. A pass there counts as flaky.
- **Fix:** D4 states that a result holding a budget finding never passes through a rerun. Either the rerun's verdict keeps the first run's budget findings, or such a result skips the rerun whatever else it holds.
- **Evidence:** `internal/landingshed/verifygate.go:386-415`; `internal/websterengine/verifygate.go:577-604`.

F2 — MEDIUM, design. Location: `decision-record.md` D4, Bound vs Rationale.
- **Summary:** D4's rationale bars a cold fixer from budget findings, because a fixer told to turn the gate green would delete tests to meet a time. But a mixed result "takes the existing path", which spawns that cold fixer with the whole report, budget finding included.
- **Fix:** D4 states whether a mixed result's fixer is handed the budget finding. The rationale requires that it is not.
- **Evidence:** `decision-record.md` D4 Bound and Rationale lines.

F3 — MEDIUM, design. Location: `decision-record.md` D3, "a re-run killed or failed leaves the first measurement standing".
- **Summary:** D3 says what a failed re-run does to the measurement, not to the gate's verdict. A re-run test failure is a judged failure on the same tree. D2 says a failed package "already fails the run", yet the first run passed, so the record leaves open whether the call fails on it.
- **Knock-on:** D4's "both measured times" has no second time in that case.
- **Fix:** D3 states whether a test that fails in the budget re-run fails the call, and what D4's finding then reports.
- **Evidence:** `decision-record.md` D2 ("A package that failed or was killed is not checked; it already fails the run") and D3 (killed or failed re-run).

F4 — MEDIUM, design. Location: `decision-record.md` D5 ("it runs the whole tree over the tiers the exemptions are seeded from … with no test held back") and D6 (ceilings picked from "newest Finalize records").
- **Summary:** a `finalize` key call is not always whole. Finalize narrows it with `--diff`, and with `--tier0-base` it runs tier0 over the diff alone. In a narrowed call, a test marked `//lym:watch` is skipped unless a changed file matches it, and D3 keeps that selection.
- **Consequences:** an exempt package measured in a narrowed `finalize` call holds back watched tests. It can read under the default and be reported droppable while its whole-run time is over. D6 can seed a ceiling from such a short measurement, and a later whole Finalize then fails the package for no change of its own.
- **Fix:** D5 and D6 count only a whole (unnarrowed) `finalize` call's measurement.
- **Evidence:** `internal/gateslot/template.yaml`, the `gate.gates` comment (finalize narrowing); `pattern/PATTERN-test-speed.md:208` (a narrowed gate skips a watched test).

F5 — LOW, consistency. Location: `decision-record.md` D3 ("inside the same gate call and its held slots … routed farm or local like any tier run of the call") vs the Constraints line on `PATTERN-gate-slot` ("adds no slot holder").
- **Summary:** a tier run whose first attempt went to the farm holds no local slots. Its local rerun takes local slots of its own, so a budget re-run routed local after a farm run cannot stay "inside the held slots". D3 and the constraint do not say which slots such a re-run takes.
- **Fix:** D3 names the slots a re-run routed differently from its first run takes, and keeps the constraint true.
- **Evidence:** `internal/gatecli/tierrun.go:78-80` (`rerunWait`, a rerun that took local slots of its own after a farm attempt).

I made no tool calls and created no throwaway repository.
