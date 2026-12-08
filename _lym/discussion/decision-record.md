## Goal

```markdown
A diff_only or low-risk narrowing under the dotnet scoper ANDs the selected class terms with the tier's own test filter. When none of the selected classes passes that filter, the tier still builds and starts the test host, then discovers no test. Skipping such a tier means evaluating each tier's vstest filter (categories, traits, names) against the selected test classes before the run, and no code does that today. The ruling on finding F6 of task finalize-gate-scales-with-change accepted the cost of that build rather than add this machinery inside that task.

The arbiter of run finalize-gate-scales-with-change left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the gap as the summary's fifth Design decisions bullet states it. A narrowed .NET tier whose filter excludes every selected class still builds. Its filtered vstest run discovers no test and passes (internal/gatecli/countersdoc.go:62-65), so the landing pays one build and never fails for this reason.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - call-filter-precedence-untested (class design, severity MEDIUM, open in rounds 1)
  - category-sources-read-as-none (class design, severity MEDIUM, open in rounds 1)
  - open-class-name-untested (class design, severity MEDIUM, open in rounds 1)
  - partial-class-parts-judged-alone (class design, severity MEDIUM, open in rounds 1)
  - renamed-test-judged-by-source-name (class design, severity MEDIUM, open in rounds 1)
  - unseen-base-class-ignored (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
