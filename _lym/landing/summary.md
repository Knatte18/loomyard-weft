# Warn the darn writer and its parent before its time limit stops it

The darn writer's session was stopped when `darn.writer_timeout_min` ran out, with no notice beforehand.
A session waiting on healthy background shells was stopped with that work in flight and had no turn in which to record its state,
and nothing told the parent that the limit was near.

Closes #311

## What changes

- **A deadline notice in shuttle.**
  `shuttleengine.Spec` gains `DeadlineNotice`, holding a `Lead` and the full name of the config key that sets the run's limit.
  Once the run deadline is `Lead` away or nearer, the wait loop does two things.
  It sends the runner's notifier one `Shuttle notice:` line naming the agent, the limit, the time left
  and the key to raise before the stopped step is resumed.
  It also types one line into the session, through the gated send, naming the clock time it will be stopped at.
  The line asks the session to commit what is done and to write down the state of what still runs,
  such as each background shell, where a fresh session that takes the work over will read it.
  Neither warning stops the session or changes the run's outcome.
- **Retries and moved deadlines.**
  A line the session does not take is tried again on a later tick, at least 30 seconds after the last attempt ended,
  until the deadline.
  A pause defers both warnings, since it moves the deadline out.
  A deadline that moves out by more than the lead after the warnings began is warned about again.
  A runner with no notifier still types the line, and a notifier error is only logged.
- **Seat tables pass it to their chair.**
  `seatengine.Table` gains `DeadlineNotice`, which `seatSpec` puts on the chair's spec alone.
- **A darn setting.**
  `darn.yaml` gains `writer_timeout_notice_min`, with a template default of 15, so the warning is on by default;
  0 turns it off.
  `DarnTable` sets the lead from it and names `darn.writer_timeout_min` as the limit's key.
  `LoadConfig` refuses a negative value.
  A lead at or past the timeout is accepted and warns as the session starts,
  so a configuration that sets `writer_timeout_min` low is not refused.

## Design decisions

- The notice lives in shuttle's wait loop, which holds the run deadline as pauses and machine sleeps move it.
- The running session's deadline cannot be extended.
  The parent's notice says that the session keeps its limit and names the key that gives the fresh session of a resumed
  step more time.
- A session waiting on live background shells gets no extra time at the deadline.
  The typed line asks it to record what those shells are doing while it still can.
- The 30-second retry spacing counts from the end of an attempt,
  because each attempt may wait out the send-ready window, which holds off the loop's other checks.
- The typed line names a clock time rather than a duration, so a line the session takes late still reads true.
- A deadline that moves out by the lead or less is not warned about again,
  so the session can be stopped later than the time already named.

## To check by hand

- Retry spacing of the deadline line, in `watchDeadline` (`internal/shuttleengine/deadline.go`):
  spacing counted from the start of an attempt lets a busy session hold the wait loop in the send almost without a break.
  Check that `lastTry` is taken after `sendWithin` returns.
- The retry of a line the session does not take, in `TestWait_DeadlineNotice`
  (`internal/shuttleengine/deadline_test.go`):
  check that the busy-session row pins both the retry and its spacing.
- The pause deferral, in the same test:
  check that the pause row would fail if `watchDeadline` ignored `run.covered`.
- The tests drive a fake clock and a fake pane.
  Watch a live darn writer, for instance with a short `writer_timeout_min`, take the typed line and its parent get the notice.

## Tests

- `TestWait_DeadlineNotice` drives `Run.Wait` and pins when each warning goes out and what it names:
  a lead reached mid-run or already passed at the start, a zero lead, a missing or failing notifier,
  a notice with no limit key, a busy session, a pause, and a deadline moved out before or after the line lands.
- `TestSeatPrompts_ValuesPromptsAndSpecs` pins that the chair's spec carries the table's notice and an advisor's does not.
- `TestDarnSpec` pins the table's lead and limit key.
  `TestLoadConfig` covers the template default, 0, a lead past the timeout and a negative value.
- `TestModules_EveryTemplateKeyClassified` lists the new key among darn's local keys.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
