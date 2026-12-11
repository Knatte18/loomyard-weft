## Goal

```markdown
The launch write probe tests a guarded directory at its own path only, so a tent policy that grants write on a subdirectory or file beneath the Claude plugin tree, a repository's hooks directory, lym's install directory or Bolt's config directories goes undetected. The tent-policy-probe run accepted this gap and documented it. Closing it means walking every directory beneath a guarded directory and append-testing every regular file there. Before that lands, measure the walk's time on a real account's plugin tree cache against the check's timeout.

The arbiter of run tent-policy-probe left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept the gap: keep probing a directory at its own path only. The fixer states in docs/research/llm-code-run-unconfined.md's outcome, its docs/research/README.md entry, the internal/shuttleengine package doc and the internal/tenting Check and probeScript doc that a write grant on a subdirectory or file beneath a guarded directory (such as one plugin's install directory or hooks/pre-commit) is not detected.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - beneath-opens-route-untested (class design, severity MEDIUM, open in rounds 1)
  - beneath-walk-fails-open (class design, severity MEDIUM, open in rounds 1)
  - walk-timing-setup-unnamed (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
