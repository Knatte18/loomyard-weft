## Goal

```markdown
## What was seen

Bolt keeps `raddle/<sketch slug>/` for every Sketch a raddle run ever filed:
`proposal.yaml`, `cold-proposal.yaml`, `decision-record.md` and `store.json`.
`lym board prune` never touches it (`internal/boardengine/doc.go`, "Raddle store"), so the directory grows with every raddle run,
while the rest of Bolt drops an entry's files once it is done and pruned.

The store serves three readers:
- `FileRaddle` reads `store.json` as the filing's done marker, so a filing runs once.
- The board's write critical section refuses a new entry under a slug the store holds.
- `lym report raddle` compares each Sketch's predicted cost with what its filed parts cost.

## Idea

`lym board prune` removes a Sketch's store once every entry it filed, and the raddle run's own entry, is done and pruned.
The done marker and the slug guard then have nothing left to guard.
`lym report raddle` reads a removed store from Bolt's git history, which it already reads, with the archive tags,
so a pruned Sketch still shows in the report.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-cf7159 -->
- Ruled by arbiter on 2026-12-10, on finding F4, at round 1 at Code-Bouncer of run raddle-store-prune: Keep the wider trigger in offBoard. A store goes once neither its Sketch nor any slug it filed is on the board. That meets the goal's ground that the done marker and the slug guard then guard nothing. Narrowing the trigger would need rename history the board does not keep, which is outside the task's scope. The fixer has no work from this finding.
<!-- /lym:ruling arbiter-r1-cf7159 -->

<!-- lym:ruling arbiter-r2-c79014 -->
- Ruled by arbiter on 2026-12-10, on finding F2, at round 2 at Code-Bouncer of run raddle-store-prune: Keep offBoard's wider trigger, as ruling arbiter-r1-cf7159 says: a store goes once neither its Sketch nor any slug it filed is on the board. That meets the goal's ground that the done marker and the slug guard then guard nothing. Narrowing the trigger needs rename history the board does not keep, which is outside the task's scope. The fixer has no work.
<!-- /lym:ruling arbiter-r2-c79014 -->
