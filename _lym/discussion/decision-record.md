## Goal

```markdown
## Aim

Rewrite the tests of `internal/boardengine` the way 42172d7c2 rewrote `internal/fabricengine`: replace the narrow tests with a few broad flow tests that each build one fixture and walk a whole flow through it, asserting at each step.

## Why

`lym gate report` (2026-12-19) puts this package among the costliest in the gate: about 5382 git calls and 22 CPU seconds per tier run. Git process starts from per-test fixtures are the cost, as `docs/research/test-git-call-sources.md` found. The fabricengine rewrite is the one gate-speed change that cut a package by a large factor.

## Done when

- Every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- The package's git calls per tier run, as `lym gate report` gives them, fall by at least half.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-3-review.md; fixer report: _lym/reviews/code/round-3-fixer-report.md.
  - owner-fixture-copy-repeats-path-literals (class design, severity BLOCKING, open in rounds 3)
  - registered-hub-copied-after-replayers-installed (class design, severity BLOCKING, open in rounds 3)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-1224e1 -->
- Ruled by parent on 2026-12-19, on finding F1: Accept 4,090 tier1 git calls (24% under 5,382) with no check dropped in place of the halving; the census puts 3,128 in the code under test and shared hub builds, beyond a test rewrite.
  Follow-up work outside the run, filed as the board note boardengine-git-calls-rest.
<!-- /lym:ruling parent-1224e1 -->

<!-- lym:ruling parent-b674ad -->
- Ruled by parent on 2026-12-19, on finding F2: Accept at the hard cap; the move of InstallReplay into each subtest after its copy goes to the follow-up task, which rewrites these fixtures next.
  Follow-up work outside the run, filed as the board note boardengine-git-calls-rest.
<!-- /lym:ruling parent-b674ad -->

<!-- lym:ruling parent-b1d9fe -->
- Ruled by parent on 2026-12-19, on finding F3: Accept at the hard cap; deriving newOwnerFixture's paths from the template's fixture goes to the follow-up task, which rewrites these fixtures next.
  Follow-up work outside the run, filed as the board note boardengine-git-calls-rest.
<!-- /lym:ruling parent-b1d9fe -->
