# Gate package time budget fails under host load with every test passing

`gate-budget-host-load` · Task · bug, enhancement, gate, farm · draft

Depends on: [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md), [`typescript-red-first-docs`](design-typescript-red-first-docs.md), [`quarry-typescript-alphabet`](design-quarry-typescript-alphabet.md), [`redfirst-dotnet-clr-crash`](design-redfirst-dotnet-clr-crash.md), [`farm-pair-venv-warning`](design-farm-pair-venv-warning.md), [`test-dash-core-dumps`](design-test-dash-core-dumps.md), [`farm-uv-go-tiers`](design-farm-uv-go-tiers.md)

Two gate fixes in `lym gate test` (internal/gatecli and its tier runs), bundled by triage.
Issue #420, a farm gate green over a test skipped for a missing host capability, is in task `farm-uv-go-tiers`.

## 1. Package time budget fails under host load with every test passing

From issues #421 and #423.

Gate runs with `--host local` waited a long time for a gate slot.
Under that load, `internal/areacli` went over its 60 s budget although every test in it passed.

The `Code-Burler-Fix` gate of task `typescript-scope-row` failed on a time budget finding alone ("other failures: none"):

```
gate test: tier1 ran github.com/Knatte18/loomyard/internal/gatecli over its time budget, and the change touches it; running it once more alone with the test cache off
ok  	github.com/Knatte18/loomyard/internal/gatecli	205.128s
gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/gatecli took 117.1s on neve and 205.1s on neve in its re-run, over its budget of 110s, its exemption; slowest tests: TestFarmWorktreeFlowsOnOneLiveFarm 114.7s, TestFarmListenAuthenticatesTheFarm 90.5s, TestFarmLeaseFlowsOnOneLiveFarm 88.3s, TestGateTest_DetachedRun_FrontLifeCycle 82.5s, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns 79.7s
```

The confirming re-run took far longer than the first run on the same host,
so the wall time follows the host's load more than the change, though the load was not measured.

What to do:

- Check whether `internal/gatecli` is over its budget on an idle host; if it is, cut its tests as PATTERN-test-speed asks.
- Make the per-package budget tolerant of host load:
  scale it, report a load-induced overrun apart from a test failure,
  or have the confirming re-run discount or refuse a measurement taken on a loaded host.

## 2. Rerun a crashed shared build in lym gate test

Task `redfirst-dotnet-clr-crash` first gave the shared build step of `lym gate test` one rerun after a crash signal
(exit 128 plus SIGABRT and the like), as a crashed tier run already gets,
after an Internal CLR error (exit 134) in a dotnet fixture build failed the upkeep gate once.
Its review ruled the gate-wide rerun out of that task's scope and it was reverted:
`runBuild` in internal/gatecli/build.go went back to a single run, while `crashSignalOf` stayed.

What to do: decide whether `lym gate test` should rerun a crashed shared build on every hub.
If yes, add the rerun to `runBuild` and a line to the shared-build entry in pattern/PATTERN-gate-slot.md.
