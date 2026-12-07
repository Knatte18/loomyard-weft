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
