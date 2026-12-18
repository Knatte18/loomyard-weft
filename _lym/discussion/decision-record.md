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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-8b337c -->
- Ruled by parent on 2026-12-18, on finding F2: Accept the gap (a): a file an earlier card writes and a later card removes is a rare multi-card --card case, the behaviour predates this diff, and building (b) widens the task's scope past the extensionless-target count it fixes.
<!-- /lym:ruling parent-8b337c -->

<!-- lym:ruling arbiter-r1-8869ec -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run planparser-extensionless-targets: Accept the gap: a file that an earlier card in a gated set writes and a later card removes is still listed for go test. This predates the diff and is outside the goal of counting an on-disk extensionless file target for its parent directory, so this run builds no rule for it.
  Follow-up work outside the run, filed as the board note planparser-exten-followup-8869ec (CardPackages lists a path written then removed within one gated card set).
<!-- /lym:ruling arbiter-r1-8869ec -->

<!-- lym:ruling arbiter-r2-2d0492 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 2 at Code-Bouncer of run planparser-extensionless-targets: Accept the gap, as the parent's and the round-1 arbiter's rulings already do. A file that an earlier card in a gated set writes and a later card removes is still listed for go test. This predates the diff and lies outside this task's goal, and the existing note planparser-exten-followup-8869ec tracks it.
<!-- /lym:ruling arbiter-r2-2d0492 -->
