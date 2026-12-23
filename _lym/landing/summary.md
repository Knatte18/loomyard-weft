# Read llm driver liveness from session hook writes as well as the beat

With no driver lock or run lock held, the only record the dobby had of a live llm driver was the beat of its
`--until-stop` waiter.
That missed two cases:

- An llm driver handling a yielded step or a loop error stop runs no waiter while the child still reads running.
  Once the beat went stale, the dobby gave a probe pass at every tick.
- A driver strand that came up in a halt and died before its first waiter wrote no beat.
  `HaltQuiet` kept reading the revive as spent and never revived it.

The driver's liveness is now read from the beat and from the files the engine hooks write in the driver session's run
directory (the events file and the activity stamp).
Both the "child is driving" check and the unspending of a "no driver strand" revive use this reading.

## Design decisions

- `battenshed.DriverRecords` holds the beat path and a `Session` reader.
  `DriverLive` replaces `DriverBeatLive`, and `HaltQuiet` takes `DriverRecords` in place of the beat path.
- `shuttleengine.ReadStrandHookActivity` returns the newest hook write over every recorded run of the pair's driver
  strand, whatever the run's outcome.
  A session that has ended therefore still reads as live until its last write is older than
  `shedverbs.DriverBeatStale`.
- The session is read only when the beat does not decide, so an unreadable session never hides a beat that does.
- Known gap: no hook writes while one tool call runs that makes no tool calls of its own.
  With no waiter running, such a call longer than `shedverbs.DriverBeatStale` lets the driver read as not live
  until it ends.

## To check by hand

- The new reading was not tried against a real llm driver session.
  Check that the dobby holds back probe passes while the driver handles a yield.

## Merge danger

**Door:** two-way
**Blast radius:** batten
