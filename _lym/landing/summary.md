# A fresh auto launch in a task worktree waits for account room

Only the start of a run dobby launches was held while no Claude account admitted it.
A later fresh `auto` launch inside a running run, and a hand `lym batten run` pass,
went ahead on the account the order fell back to, although that account refused the session.
Such a launch in a task worktree now waits until an account admits it.

## Behaviour

- The launch is held before its run directory exists.
  It asks again after 15 seconds, the wait doubling to a minute, with no upper limit on the total.
  The first refusal is printed on stderr and logged.
- The admitting account is reserved for the launch to take.
- A waiting launch shows in the account block of `lym batten overview` and `lym beam status`
  as `launch <worktree> <kind>: waits on account room on <account>`, with the forecast and the time waited.
- A launch under a letter, a resume, a launch outside a task worktree and an operator's agent session do not wait.

## Design decisions

- The wait lives in `shuttleengine` behind an optional engine capability, `LaunchRoomKeeper`.
  `claudeengine` implements it, and `ReserveLaunchRoom` shares its judge-and-reserve step with `ReserveAccount`.
- A worktree that already holds an open reservation no launch took is admitted without a new judgment.
  This is how the first launch of a run dobby started takes dobby's reservation.
  The check is per worktree, so any launch there is admitted while such a reservation is open.
- Every fresh start attempt asks with its own spec,
  so the fresh fallback after a failed resume and each fresh start retry ask too.
- A pause that begins during the wait is honoured, and room is asked for again once it lifts.
- The machine's session ledger gains a `launch_waits` list, one entry per worktree of a hub.
  An entry leaves the account block three minutes after its last ask, so a launch that was killed needs no cleanup.
- The new loop is listed as an unbounded wait in `pattern/PATTERN-daemon-wakeups.md` and in `cmd/lym/daemonwakeups_test.go`.

## To check by hand

- The fresh fallback after a resume and each fresh start retry must not skip the room wait: the attempt loop of `start`
  in `internal/shuttleengine/run.go` calls `waitForLaunchClearance` on every attempt.
  No added test covers either path.
- An operator's agent session must not wait for account room: `ReserveLaunchRoom`
  in `internal/shuttleengine/claudeengine/launchroom.go` admits a spec whose config role is the agent role.
- A pause that begins during the room wait must be honoured: see `waitForLaunchClearance`
  in `internal/shuttleengine/run.go`.
  No added test covers it.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
