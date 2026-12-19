# Read an llm driver's liveness from a beat file the loop waiter writes

Until now, the only way to tell whether an llm driver's strand was live was to ask the multiplexer, which takes processes.
That cost shows in two places, and this change fixes both.

**Probe passes between steps.**
The dobby skipped probe passes for a running child only while a lock showed a driver at work.
That lock was the Go driver lock, or the run lock a step of an llm driver holds.
Between two steps of an llm driver, every probe interval still ran a full pass, at three processes each.
Now the `--until-stop` waiter writes a beat file, `driver.beat` under the run's steps directory, before its first look and at every wake.
It wakes at least once per poll ceiling.
The waiter runs inside the driver's session, so a fresh beat shows that session alive, and reading it is a file stat.
`childDriving` in `internal/battencli` now also reads a running child as driving while its beat is live.
A dead driver stops beating, and once the beat is older than `shedverbs.DriverBeatStale` (three poll ceilings), the next probe tick gives the pass again.

**A driver strand that comes up later in a halt.**
`HaltQuiet` counted a revived marker of `none` (the child had no driver strand to revive) as a spent revive.
Suppose a driver strand came up later in the same halt and then died.
Its one revive per halt then waited for a status write or a due binary re-step.
A hand-back halt never gets either.
Now `HaltQuiet` counts `none` as spent only while no driver beat is newer than the marker.
A newer beat shows a strand that came up after the finding, so the halt reads as having work, and the pass revives the dead strand once.
A pass that again finds no strand rewrites the `none` marker, so the marker is dated after the gone strand's last beat and the halt goes quiet again.
A revive marker that records an attempt is never overwritten.

Design decisions:

- The beat is the waiter's, not the agent's.
  An llm session writes nothing on a schedule, but its `--until-stop` job wakes on a timer while the loop runs.
  Between two loop runs, while the driver handles a stop, no waiter runs and the beat goes stale.
  The dobby then probes as it did before this change, so a stale beat costs a probe and never skips one that is needed.
- `shedverbs` owns the beat's format and freshness bound (`ReadDriverBeat`, `DriverBeatStale`), next to the poll ceiling the bound derives from.
  `battenshed.DriverBeatLive` and `HaltQuiet` read it from there, and `shedrun.DriverBeat` names the path.
- Only loom's loop arming sets `LoopSpec.BeatPath`.
  A loop armed without it writes no beat.
- The multiplexer-backed `DriverStrand` seam stays as it is for the pass itself.
  The beat only decides whether the dobby runs a pass.

Not run by hand: a live run where a driver session is killed between steps, to watch the dobby give the pass back once the beat goes stale.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
