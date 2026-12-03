## Goal

```markdown
## Seen (2026-12-03, landing of farm-host-silent-local)

The run's Code-Review ended on an accepted circling decision with two MEDIUM findings open:

- `gate-host-farm-claim-wider-than-code`: the text on `--host farm` claims more than the code does.
- `stays-local-line-untested`: the line printed when a tier stays local has no test.

Its landing also asks to check the `doc.go` sentence on `beam.gate_host` against `asksForFarm` and `runGreenAware` in `internal/gatecli`.

## Idea

Bring the claim and the `doc.go` sentence in line with `asksForFarm` and `runGreenAware`, and add a test for the stays-local line.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): No bug fixed: comments and test rows only

Decision: Correct the doc.go:520 and placeOn comments to what the code does, and add rows to TestRunFarmFallsBackAndRerunsLocally: a --host farm call prints the stays-local line, and a call that did not ask for the farm stays silent. No production behaviour changes, so the red-first check does not apply.

Rationale: The fixer of farm-host-silent-local already narrowed the asksForFarm comment and added the stays-local row in 3a2f0a419; what is left is text that claims more than the code and untested paths.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - stays-local-sentence-overclaims-plain-worktree (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
