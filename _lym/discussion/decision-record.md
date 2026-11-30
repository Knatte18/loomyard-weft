## Goal

```markdown
## Seen (operator, 2026-11-30)

`beam.max_runs` (`MaxRunsKey`, `internal/dobbyengine/config.go:96-105`) is worktree-wide: each beam's dobby counts only the runs it drives itself.
Three beams at 8 each can drive 24 runs on one machine, while the gate slots are shared by the whole machine.

## Operator decision (2026-11-30)

The hub needs a hub-wide max runs as well as the per-beam one.

## Idea

- A hub-level key capping the runs in flight across the prime and every beam, which every dobby checks before a start, beside its own `beam.max_runs`.
- The README's Settings table shows the hub cap beside each beam's.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
