## Goal

```markdown
## Aim

Part of project test-speed (operator, 2026-11-28: prioritise everything that lowers gate CPU and gate time and raises the landing rate).
A run often gates the same tree twice: a Code-Review fix's gate and then Finalize, or a batch gate and the plan-level verify, on a tree that did not change in between.

## Change

- When a tier run passes, lym records the result keyed by the git tree hash of the worktree, with the tracked tree clean, the tier, the resolved target set and the tier's command and env from the gate config.
- A later gate call whose key matches a recorded pass, on this machine, skips that tier and reports it as reused, naming the earlier run.
- A dirty worktree, any untracked file a test could read, a changed gate config, or a gate key that opts out takes no reuse.
- `lym gate report` counts reused tiers apart.
- Finalize's gate after its merge reuses only when the merged tree is the one gated; the landing queue's batch gate gates its chain commit, so it reuses only an exact match.

## Bounds

- A failed or abandoned run is never reused.
- Tier3 and manual tiers are out.
- No cross-machine reuse.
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
  - F2 (class consistency, severity BLOCKING, open in rounds 1)
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - F8 (class decision, severity LOW, open in rounds 1)
  - ignored-files-do-not-block-reuse (class decision, severity MEDIUM, open in rounds 1)
  - inert-carry-named-run-untested (class design, severity MEDIUM, open in rounds 1)
  - partly-reused-tier-not-counted-apart (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
