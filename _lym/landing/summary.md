# Wait out a usage limit no account switch takes, outside every deadline

A worktree held to one Claude account, or one no other account can take, gets a false answer from the account switch at a usage limit.
Until now such a run re-sent the limited turn as an API error after a 30-second back-off and ended `OutcomeAPIError` once its retries were spent.
It now waits the limit out.

## The wait in a run

- At both sites that take a false switch answer, `switchAccountAtLimit` in the Wait loop and `switchAtLoadLimit` in a start's skill-load turn,
  the turn end is held uncounted and unsent until the limit's stated reset,
  or `shuttleengine.UsageLimitFallback` (30 minutes, moved here from the Claude engine) after the limit when it states none.
  The wait never lasts longer than seven days after the limit was read, since a dated reset is parsed with no cap and may resolve a year out.
- Once the reset passes, the turn is sent again once, with a line saying the limit has reset; the load turn is typed again on the start path.
  Another limit starts another wait.
  A turn the session takes up during the wait ends it with no send.
- The run's deadline counts none of the wait: `observePause` excludes the recorded waits as it excludes pauses and machine sleeps,
  and the load path moves the deadline by each wait it ends.
  A stop still ends the run during the wait, and no re-send goes out while a pause covers the run.
- Each wait is kept in the run record as `RunState.UsageLimitWaits`, so a later Wait on the same run, after a re-attach, goes on with an unended wait
  and never counts its turn end as an API error.

## The callers that bound a run

`Runner.UsageLimitWaitWithin(guid, from, to)` reads the recorded wait inside a window, beside the pause record's paused time.
Each caller that bounds a run by a deadline of its own extends that deadline by it before every check:

- sheddriver's tackler: `extendDeadline` (formerly `extendDeadlineByPausedTime`) adds the wait to the paused time,
  and now runs before the marker check on re-entry too, not only after a timed-out Wait.
- shedarbiter's call: the same extension on re-entry, and a timed-out Wait whose deadline the wait moved past now attaches again for the remainder.
- dobby's describe and tidy strands: each tick compares against the stored deadline plus the strand's recorded wait.
- gatefixer's await: the fixer's timeout is extended by its run's recorded wait.

The orch watcher keeps its own usage-limit wait, unchanged.

## Design decisions

- A gate fixer is started with `Runner.Start` and no shuttle Wait ever runs on it, so nothing would record its wait.
  `Runner.HoldAtUsageLimit(guid, turnEnd)` gives such a run the same wait, one call per poll of its caller:
  it asks the account switch once per turn end, records the capped wait when the answer is false, reports the fixer held until the reset,
  and then sends the turn again once.
  `gatefixer.Await` calls it, through an optional `UsageLimitHolder` capability of its Starter, on a usage-limited newest turn end before it classifies the fixer dead.
  A switch that answers true keeps today's behaviour: the fixer ends and a replacement launches under the new account.
- The callers read the wait through the shuttle seams they already hold (`sheddriver.AgentShuttle`, `dobbyengine.AgentShuttle`), not through new wiring in the CLI packages.
- A switch that fails, rather than answering false, keeps today's handling of the limit as an API error.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
