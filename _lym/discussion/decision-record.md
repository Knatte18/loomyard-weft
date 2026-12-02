# Decision record — test-package-time-budget

## Goal

The gate fails a Go test package whose test run takes longer than its time budget, 60 s by default,
so a run that adds tests to a package pays for the time it adds, and package time stops growing back after every cut.
A failing package is named with its time and its slowest tests.
A package already over the default is listed as exempt with a ceiling of its own, and its exemption is reported as droppable once a run measures it under the default.

## Scope

In: the budget check in the gate's verdict for every tier run whose counter is `go-json`, local or on a farm; its two hub config keys; its findings and notices in the gate output, the gate run record and `lym gate report`; how every gate site treats a budget failure; the `PATTERN-test-speed` entry and its background.

Out:

- Cutting any package's tests: that is `cut-slow-test-packages`, and for `internal/fabricengine` the fabric test tasks.
- The Finalize test cache: that is `finalize-tier2-no-cache`.
- A per-host speed scale for farm hosts.
- `vstest` tiers: their counter reports no per-package time.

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
A package that failed or was killed is not checked; it already fails the run.
A carried or reused green tier run measures nothing and is not checked; its tree was judged when it ran.
`lym gate test --copies` calls are not checked, since their copies load the machine by design.
Rationale: the operator's aim is per package per gate call, as the `cut-slow-test-packages` figures measure it; summing over commands keeps that aim if `finalize-tier2-no-cache` splits a covering tier into several commands.
A package the run's diff touched is never cached, since its test binary changed, so caching never hides a touched package's time.

### D3 — A touched package fails only once a re-run is over too

After a tier run, the gate takes the touched set:
the packages whose directory, or a non-package subdirectory of it such as `testdata`, holds a file that differs between the worktree and its merge base with the parent branch, the set the gate's `diff` scope computes.
An untouched package over its budget gets a notice line in the output and the run record, and is not re-run.
The touched packages over their budget are re-run once, together, inside the same gate call and its held slots:
the same tier's command with the first run's selection, its filter, watch skips and `//lym:only` holds included, narrowed to those packages, the test cache off, its own tier timeout, routed farm or local like any tier run of the call.
The re-run writes no run record of its own; its measurements join the tier run's one record.
A package's time is the lower of its two measurements; a re-run killed or failed leaves the first measurement standing.
A touched package whose time is still over its budget fails the gate; one that came in under passes with a notice.
A call with no parent branch touches no package, so it only notices.
This re-run is apart from the gate's existing tier rerun: a tier rerun for a crash or shortage runs first, and the budget re-run follows the run whose verdict stands, once per tier run.
Bound: the check lets through an over-budget package the run's diff did not touch, and a touched one that one quiet re-run brings under;
it adds at most one re-run of the touched over-budget packages per tier run, bounded by the tier's timeout.
Rationale: wall time varies with the machine's other gate slots and agents, so one measurement is not stable enough to fail on;
the lower of two runs removes most load noise, and charging only the run that changed the package makes the run that adds tests pay, never a run that gates beside it.

### D4 — A budget failure names its package and reaches no cold fixer or flaky rerun

The counter keeps the elapsed time of each top-level test of a passing package, subtests left out.
A budget finding names the package, both measured times and the host of each, its budget and whether that budget is the default or an exemption, and the five slowest tests of the measurement whose time counted, with their seconds.
Its way forward is to cut the package's tests to broad ones under `PATTERN-test-speed`; it never names the exemption key, since a run's agent cannot write it.
It prints in its own line form, never as a failed test, so the failed-test parsers the Finalize flaky rerun reads list none of its tests.
The finding is a new field of `gateslot.RunRecord`, beside D3's and D5's notices.
A gate result whose only failures are budget findings is its own verdict class, which the gate's result exposes the way it exposes an unjudged result:
`verifytree.Verify` spawns no cold fixer for it and does not rerun it, the card and detach fixers spawn none, and the landing verify's flaky rerun skips it.
An agent's own gate call gets the finding back like any failure.
A row gate, Finalize's, Parent-Align's, Webster's end gate or a darn or burler row's verify, halts on it with the finding and its way forward, for the run's parent to settle by sending the run back to cut the package's tests.
Bound: a budget-only result skips the cold fixer and the reruns at every site, and nothing else; a result that also holds a test failure takes the existing path.
Rationale: a cold fixer told only to make the gate green would delete tests or coverage to meet a time, which is a design call for the writer;
a rerun of the whole verify would re-judge D3's measurement outside D3;
`PATTERN-refusal-way-forward` bars naming a step the agent's settings deny.

### D5 — An exemption measured under the default by the Finalize gate key is reported droppable

When a call of the `finalize` gate key measures an exempt package at or under the default budget, the gate prints a notice that the package's exemption can go and keeps it in the run record.
Only that key reports it: it runs the whole tree over the tiers the exemptions are seeded from (D6), with no test held back for another key.
`lym gate report` lists, after its rows, each exemption such a notice named in its record window, with the newest measured time.
The orch or the operator drops the exemption in the hub layer from the prime worktree; the gate never writes config.
Bound: a call of any other key, a cached or carried run and an unmeasured package never report an exemption droppable.
Rationale: the entry asks for the exemption to go once a cut brings the package under, and the cutting run's Finalize is where that shows; the write stays with the hub, as D1 requires.

### D6 — The orch seeds the exemptions right after the rebuild

Once this change lands and the hub's `lym` is rebuilt with it, the hub orch, working from the prime worktree, sets `package_budget_exempt` (new) in the hub layer in the same turn,
one entry for every package whose newest Finalize records show it over 60 s, each with a ceiling the orch picks from those records,
read after `cut-slow-test-packages` and `finalize-tier2-no-cache` have landed if they have, and from the newest records otherwise.
Bound: between the rebuild and the seed, a run's gate that touches a package still over 60 s can fail; the seed in the same turn keeps that window to minutes.
Rationale: an older `lym` warns on the unknown key and names a reconcile that removes it, so a seed written before the rebuild can be lost; the new `lym` knows the key, so its write is checked.

## Constraints

- `PATTERN-config-layers`, `PATTERN-config-key-names`: both keys are template keys of the gate module in `internal/gateslot/template.yaml`, classified in its `ConfigSpec`; messages name them in full through `configengine`'s key-name helper.
- `PATTERN-refusal-way-forward`: the budget finding names the way forward of D4, and broad tests reach it.
- `PATTERN-gate-slot`: the re-run of D3 runs inside the gate call's held slots and adds no slot holder; `verifytree.Verify` keeps the one verify path.
- `PATTERN-test-speed`: the tests below are few and broad at the lowest tier that fits; this entry changes, see `## PATTERN changes`.
- The measured figure rests on `go test -json`: per `go doc cmd/test2json` (Go 1.25), a package's final `pass` or `fail` event carries `Elapsed`, the seconds the test binary ran, and a cached result prints `(cached)` in its output line; the counter reads the event today in `internal/gatecli/counters.go`.
- An older `lym` warns on an unknown hub-layer key and names a reconcile that removes it, per `internal/configengine/config.go`; D6 seeds after the rebuild for that reason.

## Auto-mode assumptions

- No per-host speed scale: the budget is the same on every host, and D4's host names show a slow host.
- The default holds for every package whatever tiers a call covers, per the entry; no per-tier budget.

## Open risks

- The fabric test tasks (`fabric-tests-locks`, `fabric-tests-flows`) touch `internal/fabricengine`, so they run under its D6 ceiling: a ceiling set too tight fails them before their cut lands.
- `finalize-tier2-no-cache` is running and may split Finalize's covering tier into several commands; D2 sums a package's events over them, and whichever run lands second must keep that sum.
- `gate-filter-report-fixes` is running and changes how the gate prints its findings; whichever run lands second prints the budget finding through the other's printer.

## Acceptance criteria

- D1, D2, D3, D4: a tier1 test through `lym gate test` on a forged hub whose gate sets a 1 s default and one exemption, with a fixture package touched by the diff whose test runs over 1 s, an untouched fixture package over 1 s, and the exempt package under its ceiling:
  the run fails on the touched package alone, the finding names the package, both times, its budget and its slowest test, the untouched package yields a notice and no re-run, and the call's run record is one per tier run, holding the finding and the notice.
- D2, D3, D5: a tier0 test of the judgment over recorded measurements covers a first time over and a re-run under (pass with notice), both over on a touched package (fail), a killed re-run (first time stands), a cached package (unmeasured), a failed package (no budget finding), events summed over two commands, an exempt package under the default in a `finalize` call (droppable) and in another key's call (none).
- D1: config loading refuses a negative default or budget and a repeated package, and warns on an entry at or under the default, in the gate config's existing broad load test, tier0.
- D4: a budget-only result spawns no cold fixer and no rerun through `verifytree.Verify`, and the landing verify skips its flaky rerun for it, in their existing broad tests, tier0; a result holding a test failure too takes the existing path.
- D5: `lym gate report`'s existing report test, tier0, shows the droppable exemption line.
- Review: (D6) the change description tells the orch to seed the exemptions in the hub layer right after the rebuild, naming the key and the list shape.
- Review: `pattern/PATTERN-test-speed.md` states the package budget, its two keys, the touched-package re-run and the droppable-exemption notice.
- Review: `internal/gateslot/template.yaml` comments both keys, and the gate package's doc describes the budget finding, its verdict class and the re-run beside the existing tier rerun.

## PATTERN changes

- `PATTERN-test-speed` — changes: Writing or running a test: via `lym gate test` by key; one `tiergate.Require` tier, lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget; markers per the background.
