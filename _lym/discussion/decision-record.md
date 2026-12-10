## Goal

```markdown
Imported from [issue #428](https://github.com/Knatte18/loomyard/issues/428).

The tier-0 purity guard bans `gitexec.Run` as a raw substring match.
It also matches `gitexec.RunGit`, so a tier-0 test that references `gitexec.RunGit` but spawns no git is flagged as impure.
The author had to move such tests to tier 1, in a file of their own, only to satisfy the guard.

This is abnormal: the guard should flag calls that can spawn a process, not a longer identifier that shares a prefix.
Fix: match `gitexec.Run` as a whole identifier (word boundary after `Run`), or parse the AST for the selector, so `gitexec.RunGit` is judged on its own.

Provenance: task push-fewer-connections, from burler-code-r1.md.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-10): No test seam: the defect is in test-only guard code

Decision: The red-first gate is waived for this fix. TestTierPurityFailures and TestFirstBannedToken_MatchesWholeNames pin the fixed matcher and stay in cmd/lym/tierpurity_test.go beside it.

Rationale: The tier-0 purity guard, its matcher firstBannedToken and its token list live in cmd/lym/tierpurity_test.go, a _test.go file, so the merge base's run of the new tests runs the fixed matcher too. Moving the matcher into production code breaks PATTERN-test-only-code, and splitting it into a second test file only to fail the base build would game the check.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gitexec-run-tokens-unpinned (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
