# Give the tenter start check two minutes and report its timeouts as such

With `shuttle.tenting` on, the check of a tenter start was killed at 30 s on a busy machine,
where checks of one worktree took 17 to 32 s.
The error read `signal: killed` and told the user to make the lym binary runnable, although the binary ran.

The limit, `checkTimeout` in `internal/tenting`, is now two minutes.
A check start that the limit kills says so and names the limit and the time it ran.
A wait for the probe's lock that runs out names the lock and the limit.
The way forward is to try again once the machine is less busy,
except for a shuttle start in the prime worktree, which keeps the prime refusal's way forward.

Closes #473

## Design decisions

- The limit is raised, and a timed-out check is not retried.
- `tenting.ErrCheckTimedOut` marks a timeout, distinct from `ErrRefused` and from a tenter that cannot be started.
  It covers both the killed probe and a wait for the probe's lock that runs out.
- The same limit bounds the lock wait and the start itself, one after the other,
  so a check can now block for close to four minutes before it fails.
- Shuttle starts (the write/read probe and the socket probe), the host git open in `internal/fabricengine`
  and the red-first checkout check in `internal/gatecli` each match the new error and name their own way forward.

## To check by hand

The new tests cover a killed `CheckLine` and a shuttle start whose write/read check times out.
No test covers a wait for the probe's lock that runs out (`Confinement.Check` in `internal/tenting/tenting.go`),
or the three callers' timeout paths below:

- Host git, `openHostGitAt` in `internal/fabricengine/hostgit.go`:
  check that a timeout reports a way forward, to run the same command again once the machine is less busy.
- Red-first checkout, `checkoutReachRefusal` in `internal/gatecli/redfirstcheckout.go`:
  check that a timeout is not read as a missing grant, and says to wait until the machine is less busy, then re-run.
- Socket check, the socket probe in `checkStart` in `internal/shuttleengine/tenter.go`:
  check that a timeout says to start again once the machine is less busy.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
