# Account cap on sessions holds every run right after a quota reset

`account-cap-after-quota-reset` · Task · bug, dobby, claude · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md)

Imported from [issue #481](https://github.com/Knatte18/loomyard/issues/481).

## What happens

Right after the weekly and five-hour windows reset, the dobby starts no released task.
Both tasks of the Models hub wait with `waits on account room on A [1]`, and `lym beam status` gives the reason:

```
A [1]  5h  1% · forecast 1% · resets in 4h 53m
       7d  0% · forecast 0% · resets in 6d 18h
next auto: A [1]: no account with a login admits the session, and it ranks first of them though no rate is measured on it yet,
and 4 sessions run or are reserved on it, the most an account without one takes
```

The account is at 0 % of its weekly quota and 1 % of its five-hour window, yet no run starts.
The hub's own limits allow more: `beam.hub_max_runs` 8, and `beam.max_runs` 4 for the prime, which drives no task run.

## Why it is wrong

The cap on sessions for an account without a measured rate binds exactly when there is the most room: just after a reset.
The rate is unmeasured then because nothing has run yet, and nothing runs because the rate is unmeasured.

The count is also hard to follow. `lym tender status` across the hubs on the machine shows one busy session in this hub, the orch,
one busy darn session in another hub, and several orchs idle at `awaiting-input`.
Stopping one idle orch elsewhere did not lower the count of 4.
Nothing names the sessions counted, so the operator cannot see what to close.

## What would help

- With the windows near empty, admit sessions on the room left, and treat an unmeasured rate as no reason to hold them.
- Leave idle orchs waiting for input out of the count, or count them at their real cost.
- Name the sessions counted in `lym beam status`, beside the count.