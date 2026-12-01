# The gate fails a Go test package over its 60 s time budget

`test-package-time-budget` · Task · enhancement, gate, testkit · draft

Depends on: [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md)

## Seen (2026-12-01)

The operator's aim for gate time is that no Go test package takes more than one minute.
Nothing checks it: a run that adds tests to a package pays no cost at the gate, so package time grows back after every cut.
`lym gate report` shows the time per tier run not falling: finalize about 161 s on 2026-11-27 to 11-29 against about 316 s on 12-01, darn-write 85 s against 120 s.

## Idea

Give each Go test package a wall-time budget the gate checks, 60 s by default:
a package over its budget fails the gate, naming the package, its time and its slowest tests.
A package already over the budget is listed as exempt, and its exemption is dropped once a cutting task brings it under.
The design must settle how time is measured stably enough to gate on (load, slot sharing, a farm host's speed) and where the budget and the exemption list live.
