## Goal

```markdown
## Seen

At `beam.run_watch: stops`, the default, the dobby's run watch (`internal/dobbyengine/runwatch.go`) counts a child's shed done and the derived state `landed` as stops.
Each normal landing then mails the orch two lines, `landing` and `landed`, neither asking for any action, and each wakes the orch for a turn.
Before run watch, a landing that succeeded sent nothing unless `beam.land_notice` was on.

## Idea

- At `stops`, a normal landing sends one line, at `landed`, and no line while it is landing.
- A Land or Worktree-Teardown failure, a halt or a pause still sends its line as today.
- At the `unattended` autonomy level the orch still hears of each landing through that one line, so it can follow the runs now and then (operator, 2026-11-28).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - paused-over-done-child-uncovered (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
