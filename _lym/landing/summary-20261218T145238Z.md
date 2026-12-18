# Keep a chase wait from silencing other stalls at its place

The stall watch change in bb0b3edff listed nine open concerns under "To check by hand".
This change checks each against the code as it stands now, fixes the two that still hold, and leaves the rest as they are.

## What changes

**A chase wait quiets only the stall it names.**
A wait set with `beam chase-wait` keeps one chased stall quiet until a stated time.
Before this change, that chased stall still covered every later stall at the same stop or row except a question.
A new arbiter stall at a halt under a wait, or any other later stall at its place, then went unchased until the wait ended.
`coverStall` in `internal/dobbyengine/knockoff.go` now lets a chased stall under a wait cover no stall at all.
A stall with no wait covers as before.
`TestKnockOffs_ChaseWait` now holds one table row per kind of later stall: a question at a waited verify's row, and an arbiter stall at a waited halt's stop.

**The `beam.halt_chase_min` text names the lym pause stall.**
The template text in `internal/dobbyengine/template.yaml` listed every stall kind the setting times except a pause lym set on its own.
That stall is also chased this many minutes after it opens, so the text now says so.

## Design decisions

- A wait answers its own stall alone, so it covers no other stall of any kind.
  The earlier rule exempted questions only.
  It still let one wait silence a dead driver, an arbiter stall or a gate stall that opened later at the same place.
- These concerns from bb0b3edff no longer hold, so nothing changes for them:
  - The chase texts in `contracts/orchrole/role-chases.md` and the autonomy chase stencils now describe repeat chases, the knock-off after the second chase, and `beam chase-wait`.
  - Every place that suggests the wait command quotes the stall key.
  - The chase-count tests in `knockoff_test.go` and `runstall_test.go` pin the total number of chase lines with `requireLines`, repeats included, next to the first-chase keys. An extra or missing repeat fails them.
  - `readPauseStall` lifts the hold of a recorded pause stall once only the lym pause covers the run again. `AnotherPauseOverALymOneHoldsItsStallAndTheIntervalCountsFromTheLift` pins this.
  - The run notices read the child of a run whose batten state is running, paused or halted at its own row. A tender pause keeps the batten state running, so the lym pause stall is read too.
  - `tenderengine.Pause` clears the lym reason of a live entry whenever a request without one reaches it. A bolt hold over a lym entry writes nothing, and its lift touches only bolt-hold entries.
  - `holdRuns` in `internal/hibernateengine/wake.go` gives every pair pause it writes a lym reason. A pair that already had a pause keeps that pause's own reason, since someone chose it.

## To check by hand

The fix has unit tests only.
No live chase under a wait was run.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
