# Fix three dobby faults that stall ticks, landings and run-watch stops

Three faults in `internal/dobbyengine`: a failed notice that ended every tick, a beam that never landed after an adopt,
and a halted run the orch was never told about.

## A failed board-tidy notice ended every tick

`tick` returned the error of `tidyStep`.
`settleTidy` returns an error when its report or timeout notice does not go out,
and the hub wiring returns one while no orch strand is recorded.
With a tidy report written and no orch live, every tick therefore returned before the intake step, `landBeams`,
the `Deps.Tick` hook that ticks the autonomy module, and the clearing of `owesAll`.
A beam flagged ready never got its landing request, the autonomy module went stale,
and with `owesAll` left set `planPass` saw a start trigger on every tick and spawned full passes again.

The tidy step's failure is now logged once per episode through a new `tidyFailures` episode,
as the description step's already is, and the tick goes on.
The tidy agent's record stays, so the next tick posts the notice again.

## A beam whose parent another machine owned never landed after the adopt

When a ready beam's parent was owned elsewhere, `landBeam` posted a notice asking for `lym adopt`
and recorded an empty `LandState`.
`recordLand` treats such a step as closing the episode,
so once the adopt moved the parent here and the reading passed with no owner, the dobby never asked for the landing.

`LandState` gains `ParentElsewhere`, an open step like `Refused` and `ReviewWait`.
The owner notice is not repeated while it is the episode's latest step,
and the landing is asked once a reading passes with no owner.
A review wait or a refusal that follows the owner notice is still posted.

A beam already stuck this way stays stuck until a reading neither passes nor awaits review, which clears its step:
its record holds an empty `LandState`, which reads the same as a landing already asked, and nothing migrates it.

## A dropped run-watch line hid its stop for good

`watchRun` records a reading as `watch.Last` before the line owed for it is posted,
and `postWatchLines` drops a line after three failed posts or after an hour of awake time.
The same stop then compared equal to `watch.Last` on every later tick,
so a creel or orch outage hid a halted run until the run changed again.

Each `OwedWatchLine` now carries `Before`, the reading the memory held before the one it was owed for.
When the run's newest line is dropped, either way, `watch.Last` is restored to `Before`,
and a stop that still stands is owed again on the next tick.

## Design decisions

- Only the newest owed line restores the earlier reading.
  While newer lines are owed, `watch.Last` belongs to the newest of them,
  and restoring an older reading would owe that line a second time.
- The restore also clears the status times, so the child is read again.
  The restored reading's child part predates the stop, and a child-side stop would otherwise read as running.
- The age drop restores too, because a post that finds no orch counts no attempt and only age ends such a line.
- During a long outage a standing stop is owed, dropped and owed again, with one Warn per drop.

The package doc of `internal/dobbyengine` records the three behaviours,
and the sessions bug-hunt study and its index entry list these faults as fixed.

## To check by hand

Both points are addressed in this diff; confirm them.

- `postWatchLines` in `internal/dobbyengine/runwatch.go`:
  a run's only owed line, dropped for age, must not keep its stop as `watch.Last`,
  or an hour without an orch hides a standing stop for good.
  Both drops now go through `dropOldest`.
- `TestRunWatch` in `internal/dobbyengine/runwatch_test.go`:
  a test that drops only a first reading, with `Before` nil,
  misses the common case of a stop after a running reading, which depends on clearing `StatusSeen` and `ChildSeen`.
  The failing-post row now ticks once on the running child before the post fails.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
