## Goal

```markdown
## Seen (2026-12-04)

The prime's board tidy runs the upkeep gate (`lym gate test --gate upkeep`) on Neve after landings.
Its tier1 and tier2 runs load Neve while runs are working there.

## Operator decision (2026-12-04)

The upkeep checks stay in the board tidy, and they run on the farm, not on Neve.

## Idea

Make the upkeep gate's tiers go to the farm whenever a farm is up, whatever `beam.gate_host` and a tier's `farm: false` say, and on this machine only when no farm is reachable.
Upkeep tests that start a test farm of their own must still pass when the call itself runs on the farm; any that cannot gets a skip naming why.
Show it with an upkeep call whose placement names the farm.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
