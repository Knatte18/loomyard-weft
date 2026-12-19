## Goal

```markdown
## Aim

Rewrite the tests of `internal/battencli` the way 42172d7c2 rewrote `internal/fabricengine`: replace the narrow tests with a few broad flow tests that each build one fixture and walk a whole flow through it, asserting at each step.

## Why

`lym gate report` (2026-12-19) puts this package among the costliest in the gate: about 8586 git calls and 28 CPU seconds per tier run. Git process starts from per-test fixtures are the cost, as `docs/research/test-git-call-sources.md` found. The fabricengine rewrite is the one gate-speed change that cut a package by a large factor.

## Done when

- Every behaviour the old tests asserted is asserted by a flow test, or the change description names why it is dropped.
- The package's git calls per tier run, as `lym gate report` gives them, fall by at least half.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): No per-group measurement calls; tier1 only

Decision: Make no filtered measurement gate calls. Rank flows by reading where tests build fixtures and run git, merge those that share a fixture, and take the after figure from the verify gate's record. Rewrite the tier1 tests; the tier0 tests, which spawn no git, stay.

Rationale: Eight base-tree gate calls cost more gate time than the ranking gains, and the fixture sites are readable in the code; the git cost is in tier1 alone.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - git-call-halving-bar-not-reached (class scope, severity BLOCKING, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-41520c -->
- Ruled by parent on 2026-12-19, on finding F1: Accept the 36% cut, 8,476 to 5,464 tier1 git calls with every behaviour kept, in place of the halving; the per-flow pair builds go to the follow-up note.
  Follow-up work outside the run, filed as the board note boardengine-git-calls-rest.
<!-- /lym:ruling parent-41520c -->
