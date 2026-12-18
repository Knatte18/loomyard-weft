## Goal

```markdown
Imported from [issue #498](https://github.com/Knatte18/loomyard/issues/498).

What happened: two runs reached Code-Burler-Fix with failures the earlier code-review rows never showed. One note says a reachability guard in `cmd/lym` failed because `sandboxhub.Permits` had lost its only production caller. The other says tests in `internal/burlerengine` failed because `template_test.go` lacked include entries for two fragments added to burler stencils. Both notes say the review did not raise it, and the second says it surfaced only when a finding's fix pulled the package into the gate.

Why abnormal: Code-Bouncer ran before the review and the fix, yet the failures stayed hidden until the fixer's gate, so the fixer had to repair outside its findings.

What to do: check which packages the Code-Bouncer gate covers for a change (guards in `cmd/lym` and packages whose test data depend on changed stencils), and whether a stencil or caller change should select those tests.

Provenance: drift-defer-parent-only/burler-code-r1.md, stencil-shared-code-rules/burler-code-r1.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - embed-scan-parse-error-refuses-instead-of-whole (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
