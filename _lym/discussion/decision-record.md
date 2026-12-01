## Goal

```markdown
The check that a decision record dropped no entry (`recordHistory`, `internal/loomcli/projectrecord.go`) walks the records branch's history in-process through go-git, twice.
`lym loom validate-discussion` took 37.6 s of wall and 44.6 CPU-s on 13 156 commits; the discussion rows, Darn-Write's guard and `lym loom decision add` run the same check.

Fix idea: bound both walks at the run's first records commit, or ask `git` (`git log -- <path>` took 0.14 s).

Evidence: `docs/research/hub-services-cpu-profile.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F7 (class decision, severity LOW, open in rounds 1)
  - boundary-bullet-limits-local-git-reads (class consistency, severity MEDIUM, open in rounds 1)
  - git-log-parse-inherits-show-signature (class design, severity MEDIUM, open in rounds 1)
  - summary-speed-claims-lack-before-after (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
