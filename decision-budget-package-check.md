## Goal

The gate fails a touched Go test package over its time budget after one re-run, with hub-set exemptions

Takes: From budget-only-verdict-sites: `gateslot.FindBudgetFindings` and the budget line's form fixed in its contract (opening `budget findings: `, packages joined by `, `, `; other failures: none|stand`, `; way forward: `); this part builds `gateslot.BudgetLine` rendering that form and tests it round-trips through the finder. `finalize-tier2-no-cache` and `gate-filter-report-fixes` have landed, so this run lands second for both open risks: it sums a package's events over every command of a tier run, and prints the finding through the printer `gate-filter-report-fixes` left. It waits for `fabric-tests-flows`, the last open fabric test task, so no D6 ceiling on `internal/fabricengine` can fail that task before its cut lands.
Delivers: D1: `package_budget_sec` and `package_budget_exempt` in `gateslot` config and template, `Guard`-classified, with load refusals and the ignore warning. D2: the `go-json` counter sums closing `pass` `Elapsed` per package over a tier run's commands, leaves `(cached)` packages unmeasured and keeps top-level test times; carried, reused and `--copies` runs are not checked. D3: the touched set from `parentMergeBase` mapped to package directories, notices for untouched packages, one narrowed cache-off re-run of the touched over-budget packages under the tier run's own slots or its farm lease, which `runFarm` keeps until the re-run ends, killed on shortage, crash, memory pressure or no verdict; its measurements in their own `RunRecord` field, never in `Launches`. D4 gate side: the finding's content, its own line form, the `RunRecord` finding field, the budget-only verdict class and the budget line on every result holding a finding. D5: the droppable notice on an un-narrowed `finalize` call and its listing in `lym gate report`. D6: the change description tells the orch to seed `package_budget_exempt` in the hub layer right after the rebuild. The `PATTERN-test-speed` rule and background, the template comments and the gate package doc.
Exports: `gateslot.BudgetLine`, the two config keys, the `RunRecord` budget fields

## Scope

The part changes these packages:

- internal/gatecli (about 1150 changed lines)
- internal/gateslot (about 230 changed lines)
- pattern (about 30 changed lines)

## Decisions

### D1 — The budget and the exemptions live in the hub's gate config

The gate module gains two top-level keys beside `plan_tier0_budget_sec`:
`package_budget_sec` (new), the default wall-time budget in seconds of one Go test package in one tier run, 60 in the template, 0 turning the check off;
and `package_budget_exempt` (new), a list of entries, each a `package`, the import path as `go test -json` names it, and its own `budget_sec`.
A list rather than a map keeps import paths, which hold dots, out of config key paths; it is written whole, as one flow sequence, and messages name the key in full and the package as a value.
Both keys are classified `Guard`, so only the hub layer sets them.
Loading refuses a negative default or budget and a repeated package.
An entry whose budget is not above the default is ignored, with a load warning that it can go, so raising the default never stops the gate.
The template ships the list empty, since it holds no hub's package names.
Rationale: the gate module is hub-wide, so a task session's write to it is refused and a run cannot exempt its own package to pass the check.
An exemption carries a ceiling rather than lifting the check, departing from the entry's "exempt" on purpose: an exempt package cannot grow further while it waits for its cut.

### D2 — The measured time is the package's uncached test-binary time in one tier run

A package's measured time in a tier run is the sum of the `Elapsed` of its closing `pass` events over the tier run's `go test` commands, each the test binary's run time without the build.
Under a tier with `covers`, it holds the tests of every tier the run covers.
The counter detects a package answered by the Go test cache, by its `(cached)` output line, and such an event adds no time; a package with only cached events is unmeasured and judged neither by D3 nor D5.
A package that failed or was killed in the first run is not checked; it already fails the run.
A package that passed the first run over its budget keeps its budget finding when a test fails in D3's re-run, as D3 states.
A carried or reused green tier run measures nothing and is not checked; its tree was judged when it ran.
`lym gate test --copies` calls are not checked, since their copies load the machine by design.
Rationale: the operator's aim is per package per gate call, as the `cut-slow-test-packages` figures measure it; summing over commands keeps that aim if `finalize-tier2-no-cache` splits a covering tier into several commands.
A tier runs `go test` with `-count=1` unless its `gate.tiers.<tier>.test_cache` is true
(`TestCacheOffFlag` in `internal/gateslot/pool.go` and the `test_cache` text in `internal/gateslot/template.yaml`);
on a `test_cache` tier, a touched package whose change no test reads can answer from the cache and is then unmeasured,
which lets through only a package whose test time did not change.

### D3 — A touched package fails only once a re-run is over too

After a tier run, the gate takes the touched set:
the packages whose directory, or a non-package subdirectory of it such as `testdata`, holds a file that differs between the worktree and its merge base with the parent branch,
with no dependents added and no green-ancestor base.
An untouched package over its budget gets a notice line in the output and the run record, and is not re-run.
The touched packages over their budget are re-run once, together, inside the same gate call:
the same tier's command with the first run's selection, its filter, watch skips and `//lym:only` holds included, narrowed to those packages, the test cache off and its own tier timeout.
It takes the route of the tier run it follows and holds that run's slots: the tier run's own local slots,
or its farm attempt's lease, which the gate keeps until the re-run ends instead of releasing it with the attempt.
It goes through neither the tier's environment rerun nor the farm's local fallback:
a re-run that ends on a shortage, a runner crash, a memory-pressure stop or a farm attempt with no verdict counts as killed.
The re-run writes no run record of its own.
Its measurements are kept in a field of their own in the tier run's record, beside D4's finding, and never appended to `Launches`,
so `lym gate report`'s per-package sums count the first run alone.
A package's time is the lower of its two measurements; a killed re-run leaves the first measurement standing.
A re-run in which a test fails fails the call on that test failure like any tier run's,
and its package keeps a budget finding from its first measurement beside the failure,
so the result is mixed and takes the existing path under D4's rule for a mixed result.
A touched package whose time is still over its budget fails the gate; one that came in under passes with a notice.
A call with no parent branch touches no package, so it only notices.
This re-run is apart from the gate's existing tier rerun: a tier rerun for a crash or shortage runs first, and the budget re-run follows the run whose verdict stands, once per tier run.
Bound: the check lets through an over-budget package the run's diff did not touch, and a touched one that one quiet re-run brings under;
it adds at most one re-run of the touched over-budget packages per tier run, bounded by the tier's timeout,
and that re-run takes no environment rerun or farm fallback of its own.
Rationale: wall time varies with the machine's other gate slots and agents, so one measurement is not stable enough to fail on;
the lower of two runs removes most load noise, and charging only the run that changed the package makes the run that adds tests pay, never a run that gates beside it.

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

### D5 — An exemption measured under the default by the Finalize gate key is reported droppable

When an un-narrowed call of the `finalize` gate key measures an exempt package at or under the default budget,
the gate prints a notice that the package's exemption can go and keeps it in the run record.
Only such a call reports it, one Finalize makes with neither `--diff` nor `--tier0-base`:
it runs the whole tree over the tiers the exemptions are seeded from (D6), with no test held back for another key,
while a narrowed call skips, in each tier it narrows, each `//lym:watch` test no changed file matches.
`lym gate report` lists, after its rows, each exemption such a notice named in its record window, with the newest measured time.
The orch or the operator drops the exemption in the hub layer from the prime worktree; the gate never writes config.
Bound: a call of any other key, a narrowed `finalize` call, a cached or carried run and an unmeasured package never report an exemption droppable.
Rationale: the entry asks for the exemption to go once a cut brings the package under, and an un-narrowed Finalize call, the cutting run's or a later run's, is where that shows; the write stays with the hub, as D1 requires.

### D6 — The orch seeds the exemptions right after the rebuild

Once this change lands and the hub's `lym` is rebuilt with it, the hub orch, working from the prime worktree, sets `package_budget_exempt` (new) in the hub layer in the same turn,
one entry for every package whose newest Finalize tier-run records of scope form `all`, the whole tree, show it over 60 s,
each with a ceiling the orch picks from those records alone,
read after `cut-slow-test-packages` and `finalize-tier2-no-cache` have landed if they have, and from the newest records otherwise.
Bound: between the rebuild and the seed, a run's gate that touches a package still over 60 s can fail; the seed in the same turn keeps that window to minutes.
Until every machine of the hub runs the new `lym`, an older one warns on the key and names `lym config reconcile --layer default --apply`,
which the orch and the operator do not run in that window, since it would remove the key from the hub layer.
Rationale: an older `lym` warns on the unknown key and names a reconcile that removes it, per `warnUnknownKeys` in `internal/configengine/config.go`,
so a seed written before the rebuild can be lost; the new `lym` knows the key, so its write is checked.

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

- The fabric test tasks (`fabric-tests-locks`, `fabric-tests-flows`) touch `internal/fabricengine`, so they run under its D6 ceiling: a ceiling set too tight fails them before their cut lands.
- `finalize-tier2-no-cache` is running and may split Finalize's covering tier into several commands; D2 sums a package's events over them, and whichever run lands second must keep that sum.
- `gate-filter-report-fixes` is running and changes how the gate prints its findings; whichever run lands second prints the budget finding through the other's printer.

## Acceptance criteria

- D1, D2, D3, D4: a tier1 test through `lym gate test` on a forged hub whose gate sets a 1 s default and one exemption, with a fixture package touched by the diff whose test runs over 1 s, an untouched fixture package over 1 s, and the exempt package under its ceiling.
  The exempt package runs in well under a second with a 600 s ceiling, and the over-budget fixtures sleep well past 1 s,
  so load can only move a time further from the bound it is judged against:
  the run fails on the touched package alone, the finding names the package, both times, its budget and its slowest test, the untouched package yields a notice and no re-run, and the call's run record is one per tier run, holding the finding and the notice.
- D2, D3, D5: a tier0 test of the judgment over recorded measurements covers a first time over and a re-run under (pass with notice), both over on a touched package (fail), a killed re-run (first time stands), a re-run with a failing test (test failure plus the first time's budget finding), a cached package (unmeasured), a failed package (no budget finding), events summed over two commands, an exempt package under the default in an un-narrowed `finalize` call (droppable), in a narrowed `finalize` call (none) and in another key's call (none).
- D1: config loading refuses a negative default or budget and a repeated package, and warns on an entry at or under the default, in the gate config's existing broad load test, tier0.
- D5: `lym gate report`'s existing report test, tier0, shows the droppable exemption line.
- Review: (D6) the change description tells the orch to seed the exemptions in the hub layer right after the rebuild, naming the key and the list shape.
- Review: `pattern/PATTERN-test-speed.md` states the package budget, its two keys, the touched-package re-run and the droppable-exemption notice.
- Review: `internal/gateslot/template.yaml` comments both keys, and the gate package's doc describes the budget finding, its verdict class and the re-run beside the existing tier rerun.

## PATTERN changes

- `PATTERN-test-speed` — changes: Writing or running a test: via `lym gate test` by key; one `tiergate.Require` tier, lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget; markers per the background.
