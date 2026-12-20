# Read an llm driver as live from its session's hooks and its beat

The dobby skips a probe pass for a running child while the child's driver reads live.
It also lets a halted child's revive come back for a driver strand that showed up after a pass found none.
Until now both read only the beat the `--until-stop` waiter rewrites, which leaves two gaps:

- An llm driver handling a yielded step or a loop error stop runs no waiter and holds no lock,
  while the child's state stays running.
  Once the beat is past `shedverbs.DriverBeatStale`, the dobby read the driver as not driving and probed at every tick.
- A driver strand that came up during a halt and died before its first waiter wrote no beat.
  The halt then read the "no driver strand" revive as spent and never revived that strand.

The llm driver is a shuttle run.
Its hooks already write the run's events file and activity stamp for the whole life of the session:
at the session's start, at each prompt and turn end, and at each tool call and compaction.
Both readers now take the newer of those writes and the waiter's beat.

- `shuttleengine.ReadStrandHookActivity` returns the newest modification time of the events file or activity stamp,
  across every run of the strands a predicate accepts, whatever each run's outcome.
  It reads files only.
- `battenshed.DriverRecords` names the beat path and a session reading.
  `DriverLive` (renamed from `DriverBeatLive`) and the halt's strand-seen check read whichever record is newer.
  `HaltQuiet` now takes `DriverRecords` in place of the beat path.
- `battencli` builds the records for a child from the pair's driver beat
  and the hook activity of the pair's driver strand runs, which `loomengine.IsDriverStrand` picks out.

## Design decisions

- The waiter's beat stays.
  A driver session that waits on a background `--until-stop` is idle between turns and fires no hooks,
  so only the beat shows it alive then.
  A Go driver also writes nothing but the beat.
  The session's hook writes fill the time the beat leaves uncovered, so neither record replaces the other.
- The driver session's existing hook files are read instead of adding a hook that writes the beat.
  A new hook would have to be added to every engine and to the tented launch path.
  The events file and activity stamp are already written on every engine and in a tent.
- The stale window stays `shedverbs.DriverBeatStale`.
  If a driver thinks longer than that between tool calls, the dobby probes once, the same cost it paid before.
  An idle notice the session records after its turn ends can keep the driver live for one more window after that turn.
- A halted child whose driver run directory was removed reads no session record.
  The revive then has nothing to bring back anyway, since the strand's row is gone as well.

## Tests

- `TestReadStrandHookActivity` in `internal/shuttleengine/activity_test.go` is a new top-level test.
  No test covered a reading scoped to one strand's runs.
  It checks that the newest events file or stamp wins whatever the run's outcome, and that another strand's runs read as none.
- `TestHaltQuiet_ReadsWhetherAHaltsPassHasWorkBeforeItsReStep` gains a row.
  In it, a driver session's write after the "no driver strand" finding unspends the revive while the beat stays older.

Not run by hand: a live llm driver handling a yield past the stale window, to watch the dobby skip its probe passes.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
