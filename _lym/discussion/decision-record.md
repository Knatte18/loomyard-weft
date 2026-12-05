## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

`farm-shared-build-store` (`3bef79e21`) landed without the before and after farm timing its record's added entry asked for, and without a check that the cache trim leaves linked caches alone.

## Idea

Time one tier2 run of one package set on septim at the commit before `3bef79e21` and at `3bef79e21`, two repeats each, from `_bolt/.lym/gate/runs/*.json` (host, placement, wall_seconds), and check once that the trim leaves a linked cache in place.
Cap: one input, one farm host, two commits, two repeats each.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
