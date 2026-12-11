## Goal

```markdown
## Seen

Run `tenter-placeholders-state-probe` (2026-12-11) gives each tented start the TMPDIR placeholder as a session directory under lym's temp root.
That directory is keyed on the worktree root, so every start from one worktree shares it, and no sweep removes it.
A revival rebuilds its tenter line from a stored line and knows no session identity, so it could not key on a session.
The run's parent accepted the per-worktree directory as a ruling.

## Idea

Key the directory per session once a revival can reach a session key, such as the strand GUID a run start records.
Remove the directory when its session ends or its worktree is torn down.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-door-and-blast-radius (class consistency, severity MEDIUM, open in rounds 1)
  - sweep-doc-says-never-touches-file (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
