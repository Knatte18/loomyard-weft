## Goal

```markdown
Imported from [issue #406](https://github.com/Knatte18/loomyard/issues/406).

Seen: a darn run with profile docs, for a profiling study, wrote its whole report into its change description and committed no file. With an empty diff, PR-Review and Finalize passed without a pull request, the run ended done, and the report survived only in the records worktree's _lym/landing/summary.md, which Worktree-Teardown deletes. The parent received a PR-Review row-reached notice but no landing notice or warning. Workaround: the orch copied summary.md out before teardown and filed it on the board. Expected: a run whose diff is empty at Describe or PR-Review halts for the parent, or at least mails the parent that nothing lands, so a report kept only in the description is not lost; a bench or study run's report should land as a file.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - study-report-not-landed-as-file (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a6354f -->
- Ruled by arbiter on 2026-12-08, on finding F3, at round 1 at Code-Bouncer of run empty-diff-run-loses-report: Accept the gap. This run does not make a study run's report land as a file. The fixer corrects the change description's Design decisions bullet on darn.report_dir. The bullet must say that the docs profile sets no report_dir, so the existing passage does not reach the reported docs-profile case, and that landing a study run's report as a file is left to a follow-up.
  Follow-up work outside the run, filed as the board note empty-diff-run-l-followup-a6354f (Make a bench or study darn run's report land as a file).
<!-- /lym:ruling arbiter-r1-a6354f -->
