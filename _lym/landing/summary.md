# Bound how long a replaced binary holds every pass

Once the dobby sees its binary replaced on disk, it starts no pass until it has re-executed onto the new binary.
The re-exec waits until no pass is in flight.
A deploy follows every landing, so each landing held every run's next pass until the longest pass in flight ended.

The hold now lasts five minutes at most.
After that, passes start again even though the binary still reads as replaced,
and the re-exec runs at the next moment with no pass in flight.
A hold that lifts sooner, because the binary reads unchanged or the re-exec happens, ends as before,
and a failed re-exec still holds nothing.

## Why five minutes

The prime dobby's re-exec lines on 2026-12-19 were compared with that morning's landings on main.
On the one deploy whose binary timestamp could be read, the deploy came 26 seconds after the landing.
Measured from landing to re-exec, most holds took one to two minutes, and three took about 5, 5.5 and 10 minutes.
Each of those longer holds stopped every run's next pass for that whole time.
The five-minute bound leaves the common short holds alone and cuts off the long ones.
These figures are estimates from landing times, since the log had no line for when a hold started.

## Design decisions

- The bound is a constant, `reexecHoldBound` in `internal/dobbyengine/reexechold.go`, not a config key:
  no case needs a different bound per hub.
- The dobby now logs one line when a hold starts and one when the hold lifts at the bound,
  so later holds can be measured straight from the log.
- The hold logic is in its own file because `loop.go` is close to the file-length limit.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
