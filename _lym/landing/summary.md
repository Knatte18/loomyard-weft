# Read an llm driver's liveness from a beat file the loop waiter writes

Until now, the only way to tell whether an llm driver's strand was live was to ask the multiplexer, which takes processes.
That cost the dobby probe passes on a live child, and it delayed the revive of a driver strand that came up late in a halt.
This change narrows both with a file the driver's `--until-stop` waiter writes.

**The beat.**
The waiter writes `driver.beat` under the run's steps directory before its first look and at every wake,
and it wakes at least once per poll ceiling.
A fresh beat shows that a process ran the waiter within `shedverbs.DriverBeatStale` (three poll ceilings).
For an llm driver that process is its session, or the strand broker when the driver is tented.
Reading the beat is a file stat.

**Probe passes.**
The dobby skipped probe passes for a running child only while the Go driver lock or the run lock was held,
and an llm driver holds the run lock only during a step.
`childDriving` in `internal/battencli` now also reads a running child as driving while its beat is live.
Once the beat is stale, the next probe tick gives the pass again.
A beat as far ahead of the clock as the stale window reads as not live.

**A driver strand that comes up later in a halt.**
`HaltQuiet` counted a revived marker of `none` (the child had no driver strand to revive) as a spent revive.
A strand that came up later in the same halt and then died waited for a status write or a due binary re-step for its revive,
and a hand-back halt never gets either.
`HaltQuiet` now counts `none` as spent only while no driver beat is newer than the marker.
A newer beat makes the halt read as having work, so the next pass can revive a dead strand once.
A pass that again finds no strand rewrites the marker, which makes the halt quiet again.
A marker that records a revive attempt is never overwritten.
While a later strand stays live, the halt gets a pass at every probe tick.

Design decisions:

- The beat records that a waiter ran, not that the driver strand is alive.
  A record covering the whole life of an llm driver session is left to later work.
- `shedverbs` owns the beat's format and freshness bound (`ReadDriverBeat`, `DriverBeatStale`), next to the poll ceiling the bound derives from.
  `shedrun.DriverBeat` names the path.
- Only loom's loop arming sets `LoopSpec.BeatPath`.
- The multiplexer-backed `DriverStrand` seam stays as it is for the pass itself.

Known limits to check, both accepted:

- While a live llm driver handles a yield or error stop with the child's state still running, no waiter runs
  (`writeBeat` in `internal/shedverbs/loopwait.go`).
  The beat goes stale, so `childDriving` reads the driver as not driving and probe passes resume.
- A driver strand that dies before running its first waiter writes no beat,
  so `strandSeenSinceNone` in `internal/battenshed` leaves the `none` marker spent.
  That strand gets no revive until a status write or a due binary re-step, so in a hand-back halt it is not revived at all.

Not run by hand: a live run where a driver session is killed between steps, to watch the dobby give the pass back once the beat goes stale.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
