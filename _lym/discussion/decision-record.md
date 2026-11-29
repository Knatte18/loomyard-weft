## Goal

```markdown
## Seen

In gate-reuse-green-tree, Code-Review round 1, finding F8, accepted as a gap.
Its entry says Finalize's post-merge gate and the batch gate reuse a pass only on the exact tree.
The inert-history carry still reuses an ancestor's pass on another tree for every gate key when `gate.inert_paths` is set.
This hub sets no `gate.inert_paths`, so it does not reach this hub.

The batch gate here is the landing queue's, which verifies a batch's chain commit under the leader's Finalize gate key
(`finalize`, unless the row names a `gate_key`).
It is not `gateslot.BatchGateKey`, which is Webster's batch gate.
Since the landing queue landed (`cf0119f0a`), Finalize runs no verify at its lock-free merge;
its verify runs under the parent lock.

## Idea

`carriesOverInert` returns false when the green run's call is the Finalize gate, which covers the landing queue's batch gate.
`openGreen` already takes the call's gate key (`542a93917`); keep it on its green run and compare it there.
Check first which key names Finalize's gate in every run kind.

`gate.gates.<key>.reuse: false`, landed in the same commit, is no substitute: it stops every carry for the key, the exact-tree one too.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - finalize-scope-diff-green-ancestor-base (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
