# Bound how long a replaced binary holds every pass

Once the dobby sees its binary replaced on disk, it starts no pass, so that the passes in flight end.
It re-executes onto the new binary once none is in flight.
A deploy follows every landing, so each landing held every run's next pass until the longest pass in flight ended.

Each hold now lasts five minutes at most.
After that, passes start again even though the binary still reads as replaced,
and the re-exec runs at the next moment with no pass in flight.
A tick that does not read the binary replaced, as after a further deploy or a failed stat, ends the hold,
and the next replaced reading starts a fresh five minutes.
A failed re-exec still holds nothing.

## Why five minutes

The prime dobby's re-exec lines on 2026-12-19 were compared with that morning's landings on main.
On the one deploy whose binary timestamp could be read, the deploy came 26 seconds after the landing.
Measured from landing to re-exec, most holds took one to two minutes, and three took about 5, 5.5 and 10 minutes.
Each of those longer holds stopped every run's next pass for that whole time.
The five-minute bound leaves the common short holds alone and cuts off the long ones.
These figures are estimates from landing times, since the log had no line for when a hold started.
They cover one morning of 2026-12-19, not a day of landings.

## Design decisions

- The bound is a constant, `reexecHoldBound` in `internal/dobbyengine/reexechold.go`, not a config key:
  no case needs a different bound per hub.
- The dobby logs a line when a hold starts, and one when it lifts at the bound
  or ends on a tick that does not read the binary replaced.
  The ending line names how long the hold stood, so later holds can be measured from the log.
- The hold logic is in its own file because `loop.go` is close to the file-length limit.

## To check by hand

- The bound restarts on a tick that does not read the binary replaced (`holdsPassesForReexec` in
  `internal/dobbyengine/reexechold.go`), so deploys in quick succession can hold passes for more than five minutes in all,
  with a gap of one tick between holds.
  This is intended, each deploy getting its own hold; check that it is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
