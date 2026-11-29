# loom start and resume wait for the driver to park; add --no-wait

`lym loom start` and `lym loom resume` refused with `driver_not_parked` when they reached a halted run
whose driver had not parked yet, and left the caller to retry.
Both verbs now wait for the park and then act.

## What changes

- Over a halted run, both verbs wait while a live driver has not written its park marker,
  while the run lock is held, or while a Go driver still holds its driver lock to settle the stop.
- The wait lasts at most the keep-warm cap of the calling strand's role.
  A caller that is no strand, such as an operator's shell, gets the resolver's fallback cap.
  Past the cap the verb refuses with `driver_not_parked`.
- `--no-wait`, new on both verbs, refuses at once instead.
- A Go driver that holds its driver lock and keeps a wait record for a network failure is answered at once.
  The success envelope names the wait under `waiting`, and the driver is left waiting.
- `start` now treats a held run lock over a halted run as not parked in two more cases:
  with a parked driver, which it does not wake under the lock, and with neither a live driver nor a held driver lock,
  where it spawns only after the lock is released.
- Batten starts its child run with `--no-wait`, so a tick never blocks on the child's park.
  Inner-Run keeps retrying the refusal on later probes as before.

## Design decisions

- The pause starts at one second and doubles to eight.
  The wait is listed in `pattern/PATTERN-daemon-wakeups.md` and in the unbounded-wait file list its test reads.
- The bootstrap lock is released during every pause and taken again for each attempt,
  so a Go driver's own step, which takes that lock, is not held off.
- A pause, a change of owner or a cancel can land during the wait,
  so those restart checks (now one helper, `refuseRestart`) run again before each further attempt.
- A pause cut short by its context ends the wait, and the verb refuses as it would past the cap.
- An unreadable wait record is warned and read as none.
- The flag name is `shedrun.NoWaitFlag`.
  The one `lym loom` call batten makes today is that child start;
  any `lym loom resume` it comes to run needs the flag too.
- The `start` and `resume` help texts are shortened to fit the help length cap.
  The detail they drop is in the `internal/loomcli` package doc.

## To check by hand

- No test runs `start`'s `RunE` through to the park wait (`internal/loomcli/start.go`),
  or asserts that batten's spawn closure uses `childStartArgs` (`internal/battencli/wire.go`).
  Check both call sites by reading them.
- `start` waits for a held run lock over a halted run (`internal/loomcli/start.go`, `runDriverSpawnAndWait`).
  Check the condition that selects this wait: the run lock is held, and either a live driver is parked,
  or there is neither a live driver strand nor a held driver lock.
- The new tests use a fake clock and fake driver seams.
  A wait against a live driver that is still writing its stop report is worth trying once.

## Merge danger

**Door:** two-way
**Blast radius:** loom
