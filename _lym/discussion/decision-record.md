## Goal

```markdown
## Goal

The tests of `internal/gatecli` cost less, with no loss of what they guard.
It is the costliest package of the landing gate: about 110 CPU seconds in tier 2 by its newest cost record of 2026-12-23, with about 2,600 git calls and 2,800 processes,
and 67 seconds on the farm Septim, longer than any other package.
`lym gate report --since <date>` gives today's figures under `package_costs` and `slowest_tests`.

## The change

- Start with a measurement of which tests start the most processes and git calls, and work from the costliest down.
- Build the live farm, the hub and the worktree fixtures once for flows that can share them, instead of once per test.
- Fold narrow tests that repeat a flow into rows of a table over a pure function, or into an existing flow.
- Leave the production code alone, except to move a hard decision out of code that does I/O so that a table test reaches it.
- Replace no real farm, git or process with a recorded or faked one.

## What stays guarded

The rules of `docs/research/test-cut-fault-study.md` hold:

- A narrow test that alone guards a risk stays, or its assertion moves into a kept flow; a record or run state written wrong is such a risk.
- A refusal is judged once per verb that must make it.
  Before you delete a test of a refusal, name the kept test that drives the same refusal through the same verb.
- When a fake loses a field, check every test that set the field.

Where nothing kept covers such a break, add a row or an assertion to an existing flow, never a new narrow test.

## Check

Report the package's test count, processes and git calls before and after.
There is no target in seconds and none in deleted lines.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - dotnet-card-step-runs-over-edited-tree (class design, severity MEDIUM, open in rounds 1)
  - live-farm-not-shared-and-not-ruled (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-5e703f -->
- Ruled by arbiter on 2026-12-23, on finding F2, at round 1 at Code-Bouncer of run cut-gatecli-tests: Accept the gap and keep the code: the live farm flows already share one farm per group, and commit 34b2b4896 split them over two farms on purpose because one farm made one long serial flow; the change description gives this as the reason the live farm tests are left alone, in place of other work changing the same files.
<!-- /lym:ruling arbiter-r1-5e703f -->
