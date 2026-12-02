## Goal

A budget-only gate result is never rerun, bisected or handed to a fixer, and every row gate halts on it

Takes: D4's reader side, before any gate prints the budget line. The line's form is fixed here and in budget-package-check alike: one line opening `budget findings: `, then the over-budget packages' import paths joined by `, `, then `; other failures: none` or `; other failures: stand`, then `; way forward: ` and the way forward; the package list holds no semicolon. This part builds `gateslot.FindBudgetFindings(log string) (packages string, othersStand bool, ok bool)` beside `FindRunnerCrash`, with the prefix constant documented on it; budget-package-check builds the renderer. The D4 criterion's last clause says no test drives the queue-batch chain gate or bisection, but `TestFinalizeQueue_BisectsAFailedBatch` in `internal/loomcli/finalize_queue_integration_test.go` drives it with memory-pressure subtests: the budget-only chain case is a new subtest there, which the criterion's observable accepts.
Delivers: D4 steps: `verifytree.Result.BudgetFindings` read in `runAndRecord`'s cascade; a budget-only predicate on `Result` beside `Unjudged()`, with `UnjudgedStop`/`UnjudgedAdvice` wording; a new `verifytree` call removing one command's verified-tree entry; every site that branches on `Unjudged()` before a rerun, bisection or fixer branches on budget-only too: the landing verify's `rerunTestFailure` and `recordFailure`, `checkHead`, `verdict`, the card fixer run, Parent-Align, the row verify, the queue-batch chain gate and bisection (which give up the batch so each run lands alone), Webster's end gate, Weaver's plan-level verify and batch gate, the loomshed darn/burler row gates' `Terminal`, `webstercli` verify and the gatecli detach fixer's `endedUnjudged`; a mixed result takes the existing path, and the landing verify's, Webster's and Weaver's rerun pass returns a budget-only result on the first result's log that halts, dropping the command's entry first at Webster and Weaver always and at the landing verify when its rerun was the whole command.
Exports: `verifytree.Result.BudgetFindings`, the budget-only predicate, the verifytree entry-removal call, `gateslot.FindBudgetFindings`

## Scope

The part changes these packages:

- internal/verifytree (about 120 changed lines)
- internal/gateslot (about 30 changed lines)
- internal/gatecli (about 60 changed lines)
- internal/landingshed (about 260 changed lines)
- internal/websterengine (about 100 changed lines)
- internal/weaverengine (about 100 changed lines)
- internal/loomshed (about 45 changed lines)
- internal/webstercli (about 25 changed lines)
- internal/loomcli (about 120 changed lines)

## Decisions

### D4 — A budget failure names its package and reaches no cold fixer or flaky rerun

The counter keeps the elapsed time of each top-level test of a passing package, subtests left out.
A budget finding names the package, both measured times and the host of each, its budget and whether that budget is the default or an exemption, and the five slowest tests of the measurement whose time counted, with their seconds.
A finding whose re-run was killed names its one measured time and the kill.
Its way forward is to cut the package's tests to broad ones under `PATTERN-test-speed`; it never names the exemption key, since a run's agent cannot write it.
It prints in its own line form, never as a failed test, so the failed-test parsers the Finalize flaky rerun reads list none of its tests.
The finding is a new field of `gateslot.RunRecord`, beside D3's and D5's notices.
A gate result whose only failures are budget findings is its own verdict class, budget-only.
The gate prints its own budget line for every result that holds a budget finding, alone or beside a test, build or other failure,
and the line states whether any such other failure stands beside the findings.
`verifytree.Result` gains a field, `BudgetFindings`, read from that line,
the way `RunnerCrash` and `MemoryPressure` are read by `runnerCrashDetail` and `memoryPressureDetail` in `internal/verifytree/verify.go`.
A result is budget-only when `BudgetFindings` is set and the line states no other failure stands beside them.
Every caller that branches on `Unjudged()` before a rerun, a bisection or a fixer branches on budget-only the same way.
The sites this covers are of these classes, not a closed list:
the whole-verify reruns, such as Webster's end gate and Weaver's plan-level verify;
the landing verify's flaky rerun;
the queue-batch Finalize's chain gate and bisection, which on a budget-only result give up the batch,
so each run lands alone and its own Finalize judges its own touched set;
the row verify's `Terminal` result; and the card and detach fixers, which spawn none for it.
An agent's own gate call gets the finding back like any failure.
A row gate, Finalize's, Parent-Align's, Webster's end gate, Weaver's plan-level verify or a darn or burler row's verify,
halts on it with the finding and its way forward, for the run's parent to settle by sending the run back to cut the package's tests.
Bound: a budget-only result is never rerun, bisected or handed to a fixer at any site that reads `verifytree.Result`;
beyond that, only the carry of a mixed result's budget findings below changes.
A mixed result, one that also holds a test failure, takes the existing path with its budget findings kept out of it.
Each site that reruns a failed result reads `BudgetFindings` off the first result:
the landing verify's flaky rerun, `rerunTestFailure` in `internal/landingshed/verifygate.go`, which runs the failed tests alone when the log names them and the whole verify command otherwise;
Webster's end-gate rerun; and Weaver's plan-level verify rerun.
When the first result carries budget findings and its rerun passes, the site returns a budget-only result on the first result's log in place of the pass,
and that result halts as above.
A rerun that fails again takes the existing path.
A rerun of the whole verify command writes, on a pass, that command's verified-tree entry for HEAD's tree, and a later call of the same command on that tree skips.
Before a site whose rerun was the whole command halts on a carried budget finding, it drops that command's entry through a new `verifytree` call that removes one command's entry from the record,
so a `lym loom resume` after the halt runs the gate again.
That holds at Webster's and Weaver's sites always, and at the landing verify when its rerun fell back to the whole command.
A cold fixer handed a mixed result gets only the test failures, never a budget finding.
Rationale: a cold fixer told only to make the gate green would delete tests or coverage to meet a time, which is a design call for the writer;
a rerun of the whole verify would re-judge D3's measurement outside D3;
`PATTERN-refusal-way-forward` bars naming a step the agent's settings deny.

### Added after Discussion (parent, 2026-12-02): The implementer row is named Weave

Decision: implement-row-name renames the implementer row from Webster to Weave and shows the implementer (Webster or Weaver) beside it; it is landing on main now. Any row name this run writes or matches for the implementer row, in code, tests or text, uses Weave, and Finalize takes that change in from the moved parent.

Rationale: implement-row-name and this run both change internal/loomshed and internal/weaverengine; the rename lands first, so this run must not reintroduce the old row name.

## Constraints

- `PATTERN-config-layers`, `PATTERN-config-key-names`: both keys are template keys of the gate module in `internal/gateslot/template.yaml`, classified in its `ConfigSpec`; messages name them in full through `configengine`'s key-name helper.
- `PATTERN-refusal-way-forward`: the budget finding names the way forward of D4, and broad tests reach it.
- `PATTERN-gate-slot`: the re-run of D3 runs under the tier run's own slots or farm attempt and adds no other slot holder; `verifytree.Verify` keeps the one verify path.
- `PATTERN-test-speed`: the tests below are few and broad at the lowest tier that fits; this entry changes, see `## PATTERN changes`.
- The measured figure rests on `go test -json`: per `go doc cmd/test2json` (Go 1.25), a package's final `pass` or `fail` event carries `Elapsed`, the seconds the test binary ran, and a cached result prints `(cached)` in its output line; the counter reads the event today in `internal/gatecli/counters.go`.

## Auto-mode assumptions

- No per-host speed scale: the budget is the same on every host, and D4's host names show a slow host.
- The default holds for every package whatever tiers a call covers, per the entry; no per-tier budget.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bisect-batch-budget-only-giveup-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D4: in the existing broad tests of `verifytree.Verify`, the landing verify, Webster's verify gate and Weaver's plan-level verify, tier0:
  `verifytree.Verify` sets `BudgetFindings` from the gate's budget line on a budget-only and on a mixed result, and after the new call drops a command's entry, the next `Verify` of that command on the same tree runs instead of skipping;
  each other site halts on a budget-only result with no rerun or fixer;
  at each of the landing verify, Webster's verify gate and Weaver's plan-level verify, a mixed result takes the existing path, and its rerun pass returns a budget-only result that halts;
  at Webster's verify gate, at Weaver's plan-level verify, and at the landing verify when its rerun was the whole command, that halt drops the verify command's entry through the site's seam before it returns.
  No existing test drives the queue-batch Finalize's chain gate or bisection, so one new broad test, tier0, shows a budget-only chain result
  giving up the batch with no bisection or fixer, each run landing alone.
