# dobbyengine: chase an arbiter left without a driver and unsettled halts

The dobby now chases two stalls it never saw before: an arbiter attempt left without a driver, and a halt that carries no `settle:` stamp.
Before, the chase read only halts stamped `settle: orch`, dead drivers past the respawn cap and unanswered creel questions.
A halt handed back with no class, an escalation relayed to the parent, or a halt whose driver died before stamping it waited in silence.
So did an arbiter whose spawn failed or whose driver died during the spawn.
The chase also read only the task pair's stop record, so a batten run halted at one of its own rows (Worktree-Create, Land, Worktree-Teardown) got the driver's one notice and nothing after it.

Refs #319: this makes such a stop reach the parent at once; the render failure behind it is fixed elsewhere.

## What changes

- **Arbiter stall.**
  A run has one when its newest arbiter attempt at the current stop key has no envelope, no driver holds the run's driver lock,
  no live strand of `loomengine.ArbiterRole` exists, and the attempt's `strand_guid` is empty or its deadline has passed.
  The condition must hold for `driverStartGrace` of awake time before the stall opens, then the stall is chased at once.
  The chase line says the arbiter is missing and the stop is the orch's to settle as a hand-back of the arbiter.
  While a driver holds the lock the attempt is the driver's and is never chased, since a start can take minutes.
- **Unsettled-halt stall.**
  A run has one when it is halted, the halt carries no `settle:` stamp, and for `beam.halt_chase_min` of awake time neither a driver lock nor a live arbiter strand exists.
  Halts stamped `settle: orch` stay the existing chase's, and halts stamped `settle: operator` stay with the severe post alone.
- **Batten-run halts.**
  Runs whose batten status is `blocked`, `failed` or `awaiting`, with no cancel under way and no pause covering them, are read for the chase and the severe post.
  Their halt facts come from the prime's stop record, read as `childHalt` in `internal/battencli/dobbynotice.go` reads the pair's, through a new `BattenHalt` view in that package.
  Their driver lock is the prime's, and their arbiter attempts come from the batten run's own arbiter directory.
  A batten halt with no stamp or stamped `settle: orch` is chased after `beam.halt_chase_min`; one stamped `settle: operator` gets the severe post.
- **Shuttle lookup.**
  `internal/shuttleengine/livestrands.go` adds a lookup of a run's live strands by run and role.
  It filters the live reed strand names, parsed through `agentname`, for the role.
  `internal/beamcli/dobbydeps.go` wires it, with the arbiter attempt reader, as dobby seams.
- **Chase and severe post.**
  Both new stalls run under `beam.autonomy` `true` as well as `full`, and appear in the dobby state record as stall records.
  Their intervals count awake time, with machine sleeps removed.
  Under `full` the severe post follows one `beam.halt_chase_min` interval after the chase.
  Per stop, `readRunStall` in `severe.go` picks one stall in a fixed order: arbiter, then a `settle: orch` halt, then an unsettled halt.
- **Docs.**
  `contracts/orchrole/role-autonomy.md`, `docs/research/orch-unattended-rules.md` and the `internal/dobbyengine` package doc and template name the new chases.

## Design decisions

- No new loop or ticker: the checks run on the dobby's existing probe tick.
- A driver holding the lock, or a live arbiter strand, counts as something working to settle the stop.
  The live-strand check keeps an arbiter that was spawned but never recorded, and may still commit, from being settled twice.
- The driver park marker is no declared wait, so an unstamped halt with only that marker is chased.
  Halts the drive tracked under a non-empty class are stamped by `recordHalt` and are not unsettled-halt stalls.
- No declared wait is read here: a halt at a row that is a wait while the run runs is still chased.
- A failed read of the arbiter attempts, driver lock or live strands yields no new stall for that run and is logged once, with a recovery line when it reads again.
  A halt stamped `settle:` still goes on to its existing chase and severe post, and an unstamped halt or a recorded stop stall keeps its recorded memory.
  A failed batten stop record or child read stops every chase and post for that run.

## To check by hand

- Nothing here ran against a live hub: the tier0 tests in `internal/dobbyengine`, `internal/battencli` and `internal/shuttleengine` cover the stalls.
  Check an arbiter attempt with no strand and a released lock is chased after the start grace on a real run.
- The change carries no root-cause trailer for the #319 render failure: this change only makes such a stop reach the parent.
  The render-side fixes land in other changes.
- Check how `readStopStall` and `orphanedAttempt` in `internal/dobbyengine/stopstall.go` classify an unstamped halt while a driver lock is held; the lock holds the stall off.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

The radius is the dobby's chase and severe-post path across `internal/dobbyengine`, `internal/battencli`, `internal/beamcli` and `internal/shuttleengine`,
and the `role-autonomy.md` contract text the orch reads.
Runs in the `blocked`, `failed` and `awaiting` states now get the severe post and the chase.
