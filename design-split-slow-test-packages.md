# Gate wall time is one package long: split fabricengine and loomcli tests

`split-slow-test-packages` · Task · enhancement, gate, fabric, loom

Depends on: [`fabric-core-records-guards`](design-fabric-core-records-guards.md), [`fabric-pull-replay-test-growth`](design-fabric-pull-replay-test-growth.md), [`tier2-waiting-smoke-tests`](design-tier2-waiting-smoke-tests.md)

## Seen

The Septim bench (`docs/research/gate/septim-gate-bench.md`, 2026-11-29) ran tier1 warm in 69 s on all cores and 82 s on four.
`internal/fabricengine` alone took 65 of those 69 s; the next package took 26 s.
In tier2, `internal/loomcli` took 57 of 58 s, and the run averaged 1.3 cores.
More cores barely help: the gate waits on one package's serial tail, on Neve as on Septim.

The bench predates `03ffb8c68` and `07b2df8e6`, which moved fabric's merge, takeover, discard, pull, replay and reconcile rules and many of their tests into `internal/fabriccore`,
so fabricengine's figure needs a new measurement.
The first landing notes that the test code of `fabricengine`, `fabriccore` and `fabriccli` together barely shrank, and asks whether more should go.
Under the second it grew by a net 162 lines.

## Tried before

`docs/research/speed/fabricengine-shards-2026-11-09/report.md` sharded fabricengine's tier1 tests into two and four processes on OSL-1046 under load.
The wall did not fall: 242 s as one process, 249 s as two shards, 292 s as four.
The package used 1.23 cores of 16, and 59.5 percent of its wall was serial top-level tests that are not marked parallel.
Each git spawn got slower as concurrency rose (6.8 ms to 10.6 ms), so more shards did not finish the same spawns sooner.
The report points at fewer git processes in the serial phase and fewer serial top-level tests, not at more shards.
That run was on a loaded machine with Cortex XDR scanning every spawn; a quiet machine was not measured.
The cuts measured in `docs/research/speed/test-speed-effect-2026-11-28/report.md` show parallel rows over a hub each did help elsewhere:
`internal/battencli` fell from 44 s to 17 s and `internal/webstercli` from 24 s to 11 s.

## Idea

Cut the wall time of those two packages by the levers the shard report names:
fewer git processes in fabricengine's serial phase, and more of its top-level tests marked parallel where they share no process-wide state (working directory, environment, registered replayers).
Splitting into packages comes only after those, and only if a measurement on a quiet machine shows it moves the wall.
The remaining fabric-core tasks move more of fabricengine's code and tests into `internal/fabriccore`; this work follows them, so it builds on the moved tests.

## Measured since

`docs/research/gate-cpu-study.md` (2026-11-30): `fabricengine` is 80 % of the wall of the median tier1 run that holds it.
Alone, its median went from 41 to 48 s (11-17, 11-18) to 81 to 93 s (11-28 to 11-30), as its tier1 tests grew from 411 to 464.
`TestAnchorChange` alone took 44 s in one measured run and 22 s in another, against 9 s for the next slowest test, so it comes first: split it into parallel rows and cut git spawns in the serial tests.
