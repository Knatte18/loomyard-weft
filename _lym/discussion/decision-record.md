## Goal

```markdown
A darn writer runs no gate, so it learns that it broke a static limit only from a fixer or a halt.

## What was seen

- In five of the 17 runs of the last retro, a gate fixer had to cut a help text over its byte cap,
  which `TestCLIForm_EveryCommand` in `cmd/lym/clitree_test.go` holds.
  One of them took 15 turns and 8 minutes to move one sentence.
- `session-windows-and-env` halted because two packages each declared one test more than the merge base.
  It took an 11 minute verify run to find, then a second writer session and a second verify run of 11 minutes.

## The change

- Add a check beside `lym loom lint-comments` that reports, in seconds and with no test run:
  - each help text over its byte cap;
  - each package that declares more tests than its budget allows against the merge base.
- Read the help texts from the working tree's source, since the installed binary holds the old ones.
- Share the cap and the count with the gate, so the two cannot disagree:
  the count is `internal/gatecli/testcounts.go`'s.
- Name the check in item 6 of `contracts/stencils/darn/darn-fragment-docs-and-commits.md`, where it names `lint-comments`.
- In a repository that lacks a help cap or a test budget, the check passes and says nothing of it.

Budgets that only a run can measure, such as process and git-call cost, stay with the gate.

Operator decision (2026-12-23): do proposal 3 of the retro.
Source: `docs/research/retro/retro-20261223-153109/report.md`, proposal 3.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - helplint-reassigned-parameter-marked-whole (class design, severity MEDIUM, open in rounds 1)
  - helplint-text-dropped-silently (class design, severity MEDIUM, open in rounds 1)
  - partly-read-texts-not-told-to-writer (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
