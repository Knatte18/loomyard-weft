## Goal

```markdown
When a landing lowers a package's cost baseline (for example c1deec93e for battencli, 7e73f8e3d for several packages), a run whose branch predates that landing still runs the old, costlier tests, and its verify gate stops at Code-Burler-Fix with "rose past its cost baseline" for packages the run never touched.
It happened twice on 2026-12-19 (dobby-pass-wave-followup-0ae4d0, dobby-pass-gate-remaining-calls); both passed after merging main into the branch by hand.

## Change

Before the cost-baseline check fails a package, `internal/gatecli/ratchet.go` should check whether the branch lacks the parent commit that set that baseline.
If it does, either merge the parent branch and re-run, or judge the package against the baseline the merge base held, and name that in the gate line.
The hand-back's way forward should name the merge, not cutting tests or raising the baseline.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - gate-names-merge-but-never-merges (class decision, severity MEDIUM, open in rounds 1)
  - lacked-ignores-parent-branch (class design, severity MEDIUM, open in rounds 1)
  - one-landing-commit-per-tier (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-75842d -->
- Ruled by arbiter on 2026-12-19, on finding F2, at round 1 at Code-Bouncer of run baseline-stale-branch: The gate keeps failing the package, names the landing the branch lacks in its line and names the merge of the parent branch as the hand-back's way forward, which the sent-back run carries out. This form builds the Change's merge-and-re-run branch, so the gate does not merge and does not judge against the merge base's baseline.
<!-- /lym:ruling arbiter-r1-75842d -->
