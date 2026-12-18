## Goal

````markdown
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
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - idle-orch-goal-point-unbuilt (class decision, severity MEDIUM, open in rounds 1)
  - merge-danger-door-two-way-on-config-meaning-change (class consistency, severity MEDIUM, open in rounds 1)
  - summary-describes-prefix-refusal (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-97d39e -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run account-cap-after-quota-reset: Keep the code as it is. The existing activeSpan exclusion meets the idle-orch goal point, because an orch idle at awaiting-input runs no hooks that touch its activity stamp, so it leaves the account count ten minutes after its last tool call.
<!-- /lym:ruling arbiter-r1-97d39e -->
