# dobbyengine: a chased stall covers later stalls at its stop or row

The stall chase now orders stalls at the same place by precedence.
Before, it picked one stall per halted stop in a fixed order (arbiter, then a `settle: orch` halt, then an unsettled halt),
and it set no order at all between the stalls of a running child's row.
So an idle chase did nothing to the question asked after it, and a gate chase did not stop the question asked under it from being chased too.

## What changes

- **Place.**
  Each stall records the place it opened at, in a new `place` field of its stall record:
  `stop-<row>-<history length>-<repeats>` at a halted stop, `row-<row>-<history length>` at a running child's row.
  A carried-over stall keeps the place it was recorded with.
- **Cover.**
  A chased stall that still stands, and that no pause holds, covers every stall at its place not yet chased.
  The covered stall gets a `covered_at` time in its record and is neither chased nor posted.
  A chased idle or row-overrun stall covers only another idle or row-overrun stall.
  A chase of any other kind (halt, driver, question, arbiter, unsettled halt, gate, verify) covers every kind.
- **End of a cover.**
  A cover lasts only while its covering stall stands.
  A chased stall leaves the memory when it ends, so its place covers nothing after it.
  On the tick a cover ends, the stall's `lifted_at` is set to that tick.
  It is then chased on its own kind's interval counted from there, and under `full` it is posted one `beam.halt_chase_min` after that chase, as any stall is.
  A chased stall that a pause held stays held after the lift, as before, and covers nothing.
  The stalls it covered are chased on their own interval from the lift.
- **Stop stalls side by side.**
  `readRunStall` now returns every stall of its own the stop stands in (arbiter, unsettled halt, `settle: orch` halt, dead driver), and the cover settles which one is chased.
  `readStopStall` returns the arbiter and unsettled-halt stalls together.
  A `settle: orch` halt under a chased arbiter stall therefore gets no chase while the arbiter stall stands.
  Once that stall ends, the halt is chased `beam.halt_chase_min` later, counted from the end and not from the halt's status write.
- **Chase lines.**
  The arbiter and unsettled-halt lines now name the time the stop has stood since, in place of a minute count, and the orch's action.
  At a child's stop that action is to settle it by `lym loom resume`, a `goto` or a circling verb, or to rule on an escalation the drive handed back.
  At a batten run's own stop it is `lym batten run` or `lym batten goto` from the prime.
  The halt, driver and question lines are unchanged.
- **Docs.**
  The Chases section of `contracts/orchrole/role-autonomy.md` lists every kind with its action, then the cover rules and which kinds are never posted under `full`.
  The `internal/dobbyengine` package doc describes places and covers.

## Design decisions

- A cover is worked out again on every probe tick from the stalls that stand, so a restarted dobby gets the same result from its state record.
  `covered_at` records that a stall was covered, so the end of the cover can reset its interval.
  A record written before this change has no place on its stalls, and such a stall neither covers nor is covered.
- Stalls are taken in their read order within one tick: the stop's own stalls first (arbiter before the halt), then questions, then the running child's stalls.
  A stall chased earlier in the tick covers the ones read after it.
- A question asked while the child runs takes the row as its place, and one asked at a halt takes the stop.
  A chased question covers a later question at the same place, as the one-chase-per-place rule requires.
- The three older kinds still count wall-clock intervals, and the newer kinds count awake time; nothing changed there.

## Tests

`TestSevereHalts_ChasePrecedence` (tier0, `internal/dobbyengine/severe_test.go`) covers these cases:

- an arbiter chase covering the `settle: orch` halt at its stop, across a dobby restart;
- an idle chase followed by a question, and by a verify stall: each is still chased and posted under `full`;
- an arbiter stall that ended, followed by an idle stall at that row, which is chased and never posted;
- an answered question followed by an idle stall, which is chased;
- an unsettled halt covered by an arbiter stall, chased once the arbiter stall ends, with the interval counted on awake time across a machine sleep;
- a question under a verify chase, chased and posted once the verify ends;
- the same question when a pause held both stalls, chased from the lift while the verify still runs.

The existing arbiter and unsettled-halt tests carry the new chase lines.
The arbiter row that only checked that an orphaned attempt beside a `settle: orch` halt is chased is folded into the first case above.
Posting under `full` one interval after the chase, slow kinds never posting, and a pause holding a chase stay covered by the existing tests.

## To check by hand

- No test run backs this description: the package builds and `go vet` passes, and the tests run only in the verify that follows.
- On a live hub, check that a run whose arbiter went missing at a `settle: orch` halt gets one chase, for the arbiter, and no second chase for the halt while the attempt stays orphaned.

## Merge danger

**Door:** two-way
**Blast radius:** dobby

The dobby state record gains the `place` and `covered_at` fields, which an older binary keeps and ignores, so a revert undoes the change.
A mistake in the cover rule could silence a stall that should be chased.
It reaches every chase and severe post the dobby sends under `beam.autonomy` true or full, and the orch's reading of the Chases section.
