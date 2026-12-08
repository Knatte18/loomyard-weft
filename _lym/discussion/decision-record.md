## Goal

```markdown
Housekeeping now drops local archive tags past fabric.archive_tag_retention_days once origin holds them,
and reportengine and gatecli's readSlugFixers read local archive tags only, so a run older than the
retention leaves every lym report. The run accepted that gap; reading origin's archive tags, fetched on
demand, would bring older runs back into reports.

The arbiter of run git-repo-compaction left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept that run reports cover only the local archive-tag retention window; the fixer adds a sentence saying so to internal/reportengine/doc.go's run-unit section and rewrites PATTERN-pair-remote's `lym report landed` sentence to match.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - report-help-claims-read-only (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
