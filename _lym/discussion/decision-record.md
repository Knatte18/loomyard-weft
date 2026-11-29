## Goal

```markdown
## Seen

The Code-Review of `pr-session-mail-stand-ins` (round 1, finding F2) found that its new tier1 PR-Review mail test adds uses of `prkit.API`,
whose stand-in inventory verdict is "goes".
The tree has no recorded GitHub stand-in to drive `pullrequest.Client` over, so the parent accepted the use for that task.

## Idea

Give testkit a recorded GitHub stand-in, in the manner of the recorded tmux kit, that `pullrequest.Client` runs over,
and move the PR-Review session tests off `prkit.API` onto it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-28): The GitHub contract test sits in tier 3 and the run makes no live GitHub call

Decision: The ghrec contract test that drives real GitHub goes in tier 3, run by hand and by no gate. The run never runs it and never calls or edits a real repository or pull request. The run commits the ghrec kit, its tier-0 replay test and the contract test with its -ghrec.write mode. The PR-Review mail test stays on prkit until recordings exist. The change description names the recording step for the operator: which repository and pull request, and the tier-3 command.

Rationale: Editing a real pull request is an outward-facing act that needs the operator's word for a named repository, which no run has. The kit lands now, and the recordings follow as their own step.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - recorded-transport-failure-replays-other-text (class design, severity MEDIUM, open in rounds 1)
  - recorder-replay-behaviours-uncovered (class design, severity MEDIUM, open in rounds 1)
  - short-bound-values-and-link-header-stay-literal (class design, severity MEDIUM, open in rounds 1)
  - tier0-replay-runs-no-subtest (class design, severity MEDIUM, open in rounds 1)
  - write-mode-saves-failed-run (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
