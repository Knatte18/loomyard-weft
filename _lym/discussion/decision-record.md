## Goal

```markdown
PATTERN-lym-files says a worktree's never-tracked state lives under `.lym`,
and the machine-wide section takes only facts of the machine.
Run `reed-replay-rewr-followup-f23a98` put reed's launch scripts in a lymdirs directory outside `.lym`,
because a confined session is granted the worktree's `.lym` and must not reach the scripts;
it landed with a Pattern-Departure trailer naming PATTERN-lym-files.

## Idea

Amend PATTERN-lym-files to admit per-worktree state that a confined session must not reach,
kept under the per-user lym state directory in a named lymdirs directory.
Update PATTERN.md's entry line and the Durable and ephemeral state and Machine-wide state rules in `pattern/PATTERN-lym-files.md`,
and drop the departure once the rule covers it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - machine-wide-state-grant-overstated (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
