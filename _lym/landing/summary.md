# Stop dobby reporting runs a live batten driver handles as failing

The dobby reported runs as failing or stopped while a live `lym batten run` driver was handling them.
Two cases showed it.

- **The prime's dobby drove a beam's members.**
  A released task moved under a beam kept the prime as its parent in the dobby's cache,
  so the prime's dobby listed the member and ran a batten pass on it every tick.
  Each pass was refused with "a batten driver already drives this run";
  the dobby counted every refusal as a failing pass and mailed the orch "batten pass keeps failing".
- **The run watch reported stops the driver retries itself.**
  A transient origin failure at Worktree-Create produced a `[run watch]` line and a pause line,
  although the live driver retried and the run moved on moments later.

Closes #407
Closes #425

## What changes

- `battencli.DobbyParents` now keeps a parent for good only when the pair's origin record names it.
  A parent the board decides, for a slug with no pair yet, is kept only until `ForgetBoardAnswers`,
  which the dobby calls at the start of each tick (`beamcli` wires it into `TickStarts`).
  A task moved under a beam therefore leaves the prime's runs on the next tick.
  The origin record is read before and after the parent;
  if the record appears or goes between the reads, the answer counts as board-decided.
- The driver-lock refusal of `lym batten run` now exits with a new code, `dobbyengine.PassExitDriverLive` (82),
  set through a new `sheddriver.DriveLock.RefusalExit` field (zero keeps exit 1).
  The dobby counts that exit as no failing pass, like a covered pass, so it posts no notice.
  Any other caller that reads the exit of `lym batten run`, such as a script or an orch's hand pass, now sees 82 instead of 1 for this refusal.
  On a first pass the start is not recorded as refused:
  it backs off on the usual start backoff until the driver writes the run's status and so claims the task.
  A covered first pass still retries at once.
- The run watch skips a batten stop while the run's driver lock is held and no pause or cancel covers the run (`driverSettles` in `dobbyengine/runwatch.go`).
  The run keeps its last reading and owes no line.
  A stop the driver settles is never told;
  one it hands back is told once the lock is free.
  A pause or cancel is still told while the lock is held.
- `docs/overview.md` and the `dobbyengine` package doc describe the new hold.

## Design decisions

- The refusal is marked with an exit code rather than by matching its text, the same way the dobby already reads the covered, owned-elsewhere and catch-up exits.
- Board-decided parents are forgotten once per tick, not on every read, so one tick reads the board once for all its runs.
  A move under a beam within a tick shows on the next tick.

## To check by hand

- In a hub with a beam created from the prime, release a member task and confirm that `lym beam status` lists it only under the beam's dobby,
  and that the prime orch gets no "batten pass keeps failing" mail.
- Confirm that a stop the driver gives up on (retries exhausted) still reaches the orch as a `[run watch]` line once the driver lets go of the run.
  The unit tests cover this with a faked run view only.

## Merge danger

**Door:** two-way
**Blast radius:** batten
