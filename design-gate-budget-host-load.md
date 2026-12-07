# Gate package time budget fails under host load with every test passing

`gate-budget-host-load` · Note · bug, gate

Imported from [issue #421](https://github.com/Knatte18/loomyard/issues/421).

## What happened

Gate runs with `--host local` waited a long time for a gate slot.
Under that load, `internal/areacli` went over its 60 s budget although every test in it passed.

## Why it is abnormal

The budget overrun came from load on the machine and not from a failing test,
so the gate result depends on what else is running.

## What to do

Make the per-package time budget tolerant of host load, for example by scaling it or by reporting a load-induced overrun apart from a test failure.

Provenance: task `area-shell-bashrc`, note `burler-code-r1.md`.


## From issue #423

Imported from [issue #423](https://github.com/Knatte18/loomyard/issues/423).

## What happened

The `Code-Burler-Fix` gate failed on a time budget finding alone ("other failures: none"):

```
gate test: tier1 ran github.com/Knatte18/loomyard/internal/gatecli over its time budget, and the change touches it; running it once more alone with the test cache off
ok  	github.com/Knatte18/loomyard/internal/gatecli	205.128s
gate test: budget finding: tier1 github.com/Knatte18/loomyard/internal/gatecli took 117.1s on neve and 205.1s on neve in its re-run, over its budget of 110s, its exemption; slowest tests: TestFarmWorktreeFlowsOnOneLiveFarm 114.7s, TestFarmListenAuthenticatesTheFarm 90.5s, TestFarmLeaseFlowsOnOneLiveFarm 88.3s, TestGateTest_DetachedRun_FrontLifeCycle 82.5s, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns 79.7s
```

The run then halted `blocked` at `Code-Bouncer`.

## Why it is abnormal

The re-run that should confirm the finding took far longer than the first run (205s against 117s) on the same host.
That spread suggests the wall time follows the host's load more than the change, though the load was not measured.
Every test passed.

## What to do

Check whether `internal/gatecli` is over its budget on an idle host.
If it is, cut its tests as PATTERN-test-speed asks.
If it is not, make the confirming re-run discount or refuse a measurement taken on a loaded host.

Provenance: task `typescript-scope-row`, note `loom-halt.md`.
