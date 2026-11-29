# Warn the darn writer and its parent before its time limit stops it

The darn writer's session was stopped when `darn.writer_timeout_min` ran out, with no notice beforehand.
A session waiting on healthy background shells was stopped with that work in flight and had no turn in which to record its state,
and nothing told the parent that the limit was near.

## What changes

- **A deadline notice in shuttle.**
  `shuttleengine.Spec` gains `DeadlineNotice`, holding a `Lead` and the full name of the config key that sets the run's limit.
  Once the run deadline is `Lead` away or nearer, the wait loop does two things.
  It sends the runner's notifier one `Shuttle notice:` line naming the strand, the limit, the time left and the key to raise before the stopped step is resumed.
  It also types one line into the session, through the gated send, telling it when it will be stopped.
  The line asks the session to commit what is done and to write down the state of what still runs, such as each background shell, for a fresh session to take over.
  A line the session does not take is tried again on a later tick, 30 seconds after the last attempt, until the deadline.
  A pause defers both, since it moves the deadline out, and a runner with no notifier still types the line.
  Neither stops the session or changes the run's outcome.
- **Seat tables pass it to their chair.**
  `seatengine.Table` gains `DeadlineNotice`, which `seatSpec` puts on the chair's spec alone.
- **A darn setting.**
  `darn.yaml` gains `writer_timeout_notice_min`, with a template default of 15 and 0 turning it off.
  `DarnTable` sets the lead from it and names `darn.writer_timeout_min` as the limit's key.
  `LoadConfig` refuses a negative value.
  A lead at or past the timeout is accepted and warns as the session starts, so a task that tunes `writer_timeout_min` low is not refused.

## Design decisions

- The notice lives in shuttle's wait loop rather than in a timer in the darn producer, because only the wait loop knows the deadline as pauses and machine sleeps move it.
- The running session's deadline cannot be extended.
  The parent's notice says the running session keeps its limit and names the key that gives the fresh session of a resumed step more time.
- A session waiting on live background shells gets no extra time at the deadline.
  The warning gives it the turn it lacked, to record what those shells are doing.
- The typed line is retried at a 30-second spacing because each attempt may wait out the send-ready window, which holds off the loop's other checks.

## Tests

- `TestWait_DeadlineNotice` drives `Run.Wait` on a fake clock. It pins when each warning goes out, what they name and how many lines are typed:
  a lead reached mid-run, a lead longer than the whole timeout, a runner with no notifier, and a zero lead.
- `TestSeatPrompts_ValuesPromptsAndSpecs` pins that the chair's spec carries the table's notice and an advisor's does not.
- `TestDarnSpec` pins the table's lead and limit key, and `TestLoadConfig` covers the template default, 0, a lead past the timeout and a negative value.
- `TestModules_EveryTemplateKeyClassified` lists the new key among darn's local keys.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
