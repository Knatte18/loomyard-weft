# Dobby chases orphaned arbiters and unstamped halts, batten rows included

Two kinds of stop could sit silently until someone happened to look:

- An arbiter attempt whose spawn failed, or whose driver died during the spawn, waited out its 30-minute deadline before anything reported it (issue #319).
- A halt handed back with no `settle:` stamp got no chase at all. The existing chase only reads `settle: orch` halts. Such halts include an escalation relayed to the parent, a hand-back after a failed hand-over, a restep or network-failure halt, and a halt whose driver died before tracking its stop.

The chase also read only runs whose batten status was `running`, plus their task pair's stop record. So a batten run halted at one of its own rows (Worktree-Create, Land, Worktree-Teardown) got the driver's one notice and nothing after it.

## What changes

**Arbiter stall.**
A halted stop has an arbiter stall when all of these hold:

- its newest arbiter attempt at the current stop key has no envelope;
- the attempt recorded no strand, or its deadline has passed;
- no driver holds the stop's driver lock;
- no strand of the run's arbiter role is live.

The stall must stand for the driver-dead notice's start grace (`driverStartGrace`) of awake time before it is chased. That covers the gap between the spawn and the strand's record. Once that has passed, it is chased at once, with no `beam.halt_chase_min` wait. The chase line says the arbiter is missing and the stop is the orchestrator's to settle as a hand-back of the arbiter. While a driver holds the lock, the attempt is the driver's own and is never chased.

**Unsettled-halt stall.**
A halted stop has an unsettled-halt stall when its halt has no `settle:` stamp, no driver holds its lock and no arbiter strand is live. It is chased after `beam.halt_chase_min` of awake time. A halt stamped `settle: orch` keeps the existing halt chase. One stamped `settle: operator` keeps the existing severe post.

Under full autonomy, either new stall is posted as severe once its chase has stood one `beam.halt_chase_min` interval of awake time.

**Batten-row halts.**
The severe posts and the stall chase now also read each run whose batten status is `blocked`, `failed` or `awaiting`, unless a cancel is under way or a pause covers it. Such a run is read as its own stop:

- its halt facts come from its status and stop record in the prime, read the same way the task pair's are;
- its arbiter attempts come from its own arbiter directory;
- its driver lock is the batten driver lock.

An unstamped batten halt is an unsettled-halt stall. One stamped `settle: orch` gets the existing chase. One stamped `settle: operator` gets the severe post.

**New readers.**
- `shuttleengine.LiveStrandsOf` looks up a run's live strands by run and role in reed's status. It parses names through `agentname` and matches the role plain or numbered.
- `battencli` gains `ArbiterAttempts`, `ArbiterStrandLive`, `ChildDriverLocked` and `BattenRunHalt`.
- These readers are wired as new `SevereDeps` seams in `beamcli`'s dobby wiring.
- The pair's stop-record reader is now `recordedHalt`. It is shared by the child reading and the batten-run reading.

## Design decisions

- **Precedence.** A run has at most one stall of its own. At a halted stop, an arbiter stall comes first, then a `settle: orch` halt stall, then an unsettled-halt stall. The wider precedence between severe and slow stall kinds is not part of this change.
- **When a new stall starts.** Both new kinds start counting at the first reading where nothing is at work on the stop, not at the halt's status write. So a stop whose driver held the lock until a moment ago, or a stop first seen after a restart, is not chased at once. A held lock or a live arbiter strand ends the stall, and its interval starts again when it returns.
- **Stall keys.** An arbiter stall is keyed `arbiter-<row>-<attempt number>`. An unsettled halt is keyed `unsettled-<row>-<history length>`, since an unstamped halt has no halt key.
- **The child's driver lock.** For a task pair it is the child's driver, run or loom bootstrap lock, so a bootstrap that is still starting a driver counts as at work.
- **Where the arbiter strand is looked up.** In the reed session the arbiter runs in: the prime's for a batten run's own arbiter, and the task worktree's otherwise.
- **Declared waits.** None of the declared waits applies to a halt, so this change adds no wait readers. The driver park marker is not a declared wait: a halt that has only the marker is chased.
- **Awake time.** The new kinds count awake time, net of the machine sleeps the dobby state record holds. The existing halt, driver and question stalls keep their wall-clock intervals.

## Tests

- `TestSevereHalts_ArbiterStall` (tier0):
  - an attempt with no strand and no driver lock is chased once the grace of awake time has passed, and not before;
  - a machine sleep counts nothing toward the grace;
  - a held lock, a live arbiter strand, an attempt inside its deadline with its strand recorded, an attempt at an earlier stop key, a settled attempt and an older attempt with a newer one at the stop are not chased;
  - an attempt past its deadline is chased;
  - an attempt in a blocked batten run's own arbiter directory is chased, and its batten driver lock holds it off.
- `TestSevereHalts_UnsettledHalt` (tier0) has one row for each halt the requirement lists:
  - it covers the pair's unstamped halts, `settle: orch` and `settle: operator` halts, the batten-row halts at Land and Worktree-Create, and the full-autonomy severe post;
  - it checks that the driver lock, a live arbiter, a cancel under way and a pause each hold a halt unchased.
- `TestLiveStrandsOf` (tier0) pins the role and run filter and the reed-session-absent case.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
