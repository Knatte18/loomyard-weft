## Goal

```markdown
## Seen

On 2026-12-18 at 08:13 the writer of tenting-dotnet-nuget-denied changed its trial policy copy
and asked its parent to have the operator run `lym tenter approve` on it.
The answerer took the question and told the writer to wait for the approval, which it did.
Nothing reached the operator or the orch: no knock-off, no user note, no chase.
The run sat at Darn-Write "held running" for 30 minutes until the operator saw it.

## Idea

A question whose answer is a step only the operator can take, such as `lym tenter approve`,
is the `orch-choice` row's exclusion ("a step that needs the operator's terminal or hands").
The answerer must hand such a question on to the orch, never answer it,
and lym must then file it on the board as a `user` note naming the exact command,
the way board-policy's Notes section asks for a tenter approval (operator, 2026-12-18),
and close that note once the step shows done, such as an approval that now passes.
Beside that, a run held at a writer's row with no agent turn for a stated time
should reach the chase and the knock-off, as other stalls do.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - run-moved-on-counts-same-row-history (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
