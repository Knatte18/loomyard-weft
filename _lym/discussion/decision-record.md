## Goal

```markdown
Two faults in how Weave stops on a failed gate or verify.

## Manual parent merge when the branch lacks a cost baseline's commit (issue #545)

A run halted `blocked` at Weave twice because its branch lacked the parent commit that set a package's test cost baseline:

> batch [name] stopped: run `lym fabric merge-in main` in the [task] worktree (HEAD still lacks [commit], which set the shedengine tier1 cost baseline), then re-run `lym gate test --gate card --card [card]`
> way forward: fix what the stop names, then re-step the Weave row

The run waits on an operator for a step lym can name exactly, and the landing gate already merges the parent branch itself.
Either merge the parent branch in Weave when a budget finding says the branch lacks the baseline's landing
(escalating only on a conflict), or judge the card against the baseline of the branch's own history.

## Plan-level verify stop names no cause (issue #543)

A run halted `blocked` at Weave twice, after 2 and later 3 verify fixers:

> the plan-level verify stopped: every verify fixer is spent (3 ran) and the verify still does not pass. The verify command exited with code 1 and named no failing test.
> way forward: fix what the stop names, then re-step the Weave row

When the verify exits non-zero with no failing test, put the failing step
(budget finding, vet, lint, build, host refusal) or the log tail into the stop reason.
Start no fixer for a failure that no source edit can fix.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - rewritten-report-head-is-merge-commit (class design, severity MEDIUM, open in rounds 1)
  - shortage-label-hides-test-failures (class design, severity MEDIUM, open in rounds 1)
  - unmoved-parent-merge-climbs-ladder (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
