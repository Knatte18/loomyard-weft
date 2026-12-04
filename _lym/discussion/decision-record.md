## Goal

```markdown
## Seen (2026-12-03, operator and landing queue on main)

Eleven runs stood at Finalize, each waiting up to 30 minutes for the parent lock while the holder ran its whole finalize verify, about ten minutes a pass.
The farm `septim` was connected meanwhile with two slots and often no active run:
the listener showed `active_runs: 0` while runs queued on the lock.
A waiting run does no gate work until it holds the lock, so every failure it carries is found only under the lock.
The operator: the farm can help.

## Idea

While a run waits for the parent lock, verify its merge with the parent's current head on the farm,
so the gate under the lock finds most failures already known and fixed:

- A waiting run merges the parent's head into a scratch tree and runs the finalize gate's tiers there, placed on the farm when it has room,
  and starts its fixer on a failure before it reaches the lock.
- Under the lock, a run whose pre-verified head still matches the parent's head lands on that result;
  otherwise the holder's batch gate runs as now.
- The farm's slot count, now fixed at two per 16 threads by `farmserve.DefaultSlots`, becomes a setting, so the operator can give the farm more parallel tier runs.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F8 (class design, severity BLOCKING, open in rounds 2)
  - F9 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
