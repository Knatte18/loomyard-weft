# A fresh auto launch in a task worktree waits for account room

A run's start waited while no Claude account admitted its first session,
but every later fresh launch in the run went ahead on the account the pick order fell back to,
even when that account's forecast refused the session.
Now a fresh launch in a task worktree whose account setting is `auto` waits until an account admits its session,
and the account block of the overview shows the wait.

## What changes

- `shuttleengine.Runner` asks an engine with the new `LaunchRoomKeeper` capability for account room before it creates the run directory.
  While the engine refuses, the start asks again after 15 seconds, the wait doubling to a minute.
  The first refusal is printed on stderr and logged, and so is the admission that ends a wait.
  A resume never waits.
- `claudeengine.Claude.ReserveLaunchRoom` admits at once a launch outside a task worktree, and one under a fixed letter.
  It does the same for a worktree that still holds an untaken reservation, such as the one made for its run's start.
  Otherwise it judges the hub's accounts for the session's kind and model under the session ledger's lock.
  An admitting account is reserved for the launch, and the launch's `Prepare` takes that reservation as it already takes a run start's.
  A refusal keeps the launch's wait in the session ledger (`launch_waits`), started at its first refused ask.
- `AccountOverview` gains `Waits`: the hub's waiting launches whose last ask was in the last three minutes, longest waiting first.
  The account block of `lym batten overview` and `lym beam status` draws each as
  `launch <worktree> <kind>: waits on account room on <account>, forecast …, for <duration>`.
- The admission and reservation shared with `ReserveAccount` moved into one helper, `admitAndReserve`.
- `docs/reference/claude-accounts.md`, both package docs and `PATTERN-daemon-wakeups`'s list of waits describe the new wait.

## Design decisions

- The wait runs in the shuttle start rather than in the engine's `Prepare`.
  `Prepare` runs after the run directory exists, and an hours-long wait there would leave a directory with no run record for the orphan sweep to take.
- An admitted ask reserves the account rather than only reporting room.
  Two launches that wait on one account then cannot both start on room that admits only one, as with run starts.
- A wait leaves the ledger and the overview once its launch has not asked for three minutes, three times the longest gap between asks.
  A stopped or killed start then needs no cleanup step.
- A hand-started run's launches wait too, since the rule covers every fresh `auto` launch in a task worktree, not only a dobby run's.

## To check by hand

- A start with a stop requested while it waits for room still waits until it is killed.
  This matches the pause wait at the same point of the start, which takes no stop signal either.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
