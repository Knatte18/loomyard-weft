## Goal

```markdown
The busy hub's `creel daemon` used about 10 % of a CPU in both measured windows, two thirds of it in processes it started; two quieter hubs' daemons used about 7 CPU-s per 570 s each.
By reading the code, listing the strands asks each worktree with strands for its tmux status, every 1 to 8 s while mail pends and every 30 to 50 s from the sweep.

Fix idea: list the strands with one tmux listing of the hub's server.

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
  - directory-gone-skip-path-uncovered-after-row-removal (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
