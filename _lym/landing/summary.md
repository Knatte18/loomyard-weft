# Fix three dobby faults that stall ticks, landings and run-watch stops

Three faults in `internal/dobbyengine`, each of which left the dobby stuck until something unrelated changed.

## A failed board-tidy notice ended every tick

`tick` returned the error of `tidyStep`.
`settleTidy` returns an error when its report or timeout notice does not go out, and the hub wiring returns one while no orch strand is recorded.
With a tidy report written and no orch live, every tick therefore returned before the intake step, `landBeams`, the `Deps.Tick` hook that ticks the autonomy module, and the clearing of `owesAll`.
A beam flagged ready never got its landing request, the autonomy module went stale, and with `owesAll` left set `planPass` spawned full passes on every tick.

The tidy step's failure is now logged once per episode through a new `tidyFailures` episode, as the description step's already is, and the tick goes on.
The tidy agent's record stays, so the next tick posts the notice again.

## A beam whose parent another machine owned never landed after the adopt

When a ready beam's parent was owned elsewhere, `landBeam` posted a notice asking for `lym adopt` and recorded an empty `LandState`.
`recordLand` treats such a step as closing the episode, so once the adopt moved the parent here and the reading passed with no owner, the dobby never asked for the landing.
The ready flag is final, so nothing short of dropping and setting it again would recover.

`LandState` gains `ParentElsewhere`, an open step like `Refused` and `ReviewWait`.
The owner notice is posted once per episode, and the landing is asked once a reading passes with no owner.
A review wait or a refusal that follows the owner notice is still posted.

## A run-watch line dropped after three failed posts hid its stop for good

`watchRun` records a reading as `watch.Last` before the line owed for it is posted, and `postWatchLines` drops a line after three failed posts.
The same stop then compared equal to `watch.Last` on every later tick, so a creel or orch outage of three probe intervals hid a halted run until the run changed again.

Each `OwedWatchLine` now carries `Before`, the reading the memory held before the one it was owed for.
When the run's newest line is dropped after its failed posts, `watch.Last` is restored to `Before` and the status times are cleared, so the child is read again rather than taken from the older reading.
A stop that still stands is then owed again on the next tick.

## Design decisions

- Only the newest owed line restores the earlier reading.
  When newer lines are still owed, `watch.Last` already belongs to the newest of them, and restoring an older reading would owe that line a second time.
- The status times are cleared along with the restore because the kept child part of the restored reading predates the stop.
  Without a fresh child read, a child-side stop would read as running and stay hidden.
- A line dropped after an hour of awake time still leaves its reading in place, as before.
- During a long outage, a stop that still stands is owed, dropped and owed again every three probe intervals, with one Warn per drop.
- The package doc of `internal/dobbyengine` records all three behaviours.
  The sessions bug-hunt study's preamble and index entry now list these three of its filed faults as fixed.

## Tests

- `TestCountLandingsAndTidy` gains a subtest that ticks with a tidy report written and a failing notice.
  It checks that the tick returns nil, runs the per-tick hook and clears `owesAll`, and that the next tick posts the report and stops the agent.
- In `TestLandBeam`, the owned-elsewhere subtest now goes on past the adopt: one notice, then one landing once the reading passes with no owner.
- In `TestRunWatch`, the failing-post row now checks that the line is dropped after three posts and that the stop is posted once the post works again.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
