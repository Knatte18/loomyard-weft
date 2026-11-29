# Gate wall time is one package long: split fabricengine and loomcli tests

`split-slow-test-packages` · Note · enhancement, gate, fabric, loom

Depends on: [`fabric-core-records-guards`](design-fabric-core-records-guards.md)

## Seen

The Septim bench (`docs/research/gate/septim-gate-bench.md`, 2026-11-29) ran tier1 warm in 69 s on all cores and 82 s on four.
`internal/fabricengine` alone took 65 of those 69 s; the next package took 26 s.
In tier2, `internal/loomcli` took 57 of 58 s, and the run averaged 1.3 cores.
More cores barely help: the gate waits on one package's serial tail, on Neve as on Septim.

## Idea

Cut the wall time of those two packages: run their slow tests in parallel (`t.Parallel` where the tests share no state),
or split each package's tests into packages that `go test` runs side by side, starting from the slowest tests the bench lists.
The fabric-core tasks already move fabricengine's code and tests into `internal/fabriccore`; this work follows them, so it builds on the moved tests.
