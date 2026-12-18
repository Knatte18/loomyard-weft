## Goal

```markdown
## Seen

In run lymnet-farm-layer, card 16 renamed extensionless data files such as `lymnet/farmserve/testdata/dpkg/neve-status`
and the probes under `lymnet/testkit/farmkit/probes/`.
The card verify gate listed each of them as a Go package and failed.

## Idea

`internal/planparser` counts a card target that is an extensionless file for its parent directory, as it does for a file with an extension.
The run's commit 2c34bc1ec held such a fix in `internal/planparser/targetdirs.go` with a test in `cardpackages_test.go`;
it was reverted there as out of scope and can serve as the starting point.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-8b337c -->
- Ruled by parent on 2026-12-18, on finding F2: Accept the gap (a): a file an earlier card writes and a later card removes is a rare multi-card --card case, the behaviour predates this diff, and building (b) widens the task's scope past the extensionless-target count it fixes.
<!-- /lym:ruling parent-8b337c -->
