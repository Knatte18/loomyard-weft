## Goal

```markdown
Keeps a loaded farm connected instead of sending its calls local,
and lets a farm host run tiers with its own parallel settings.

## The silence bound may drop a loaded farm

### Seen (2026-12-01)

`gatecli-tests-memory-farm` could not reproduce why a farm call fell back to this machine under load.
Its writer found no short dial or grant timeout on the route: the lease request has no timeout and the listener start bound is 30 s.
The one short bound left is the farm connection's 15 s silence in `farmwire.DefaultTiming`.
A stall under memory pressure can drop the farm, and a call in the redial gap reads "no farm is connected" and runs locally.

### Idea

Check whether the 15 s silence bound drops a live but loaded farm, and whether a call in the redial gap should wait for the redial rather than fall back.

## A farm host runs tiers with the hub machine's parallel settings

### Seen (2026-12-01)

Septim's gate measure (`docs/research/gate/septim-gate-measure.md`) ran with Neve's tier environment, `-p=4` and `GOMAXPROCS=4`.
Septim has 16 threads and used about 6 of them; `tier1` took 136 s against Neve's 170–237 s, and `tier2` 80 s against 82–100 s.
The tier settings are sized for the hub machine and travel unchanged to a farm host.

### Idea

A farm host carries its own parallel settings for each tier, `-p` and `GOMAXPROCS`, beside its registration,
defaulting to its thread count rather than the hub machine's tier values.
A new measure on Septim with those settings is left to R1 `septim-farm-trial`, since the run cannot rely on Septim being up.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F11 (class decision, severity MEDIUM, open in rounds 2)
  - farm-tier-parallel-hub-side-not-farm-side (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
