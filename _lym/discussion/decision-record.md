## Goal

```markdown
## Goal

Every Claude Code session lym launches runs `lym claude statusline` as its status line command,
on each status line event and at its refresh interval.
Make that status line start no lym process on each refresh, or one that costs close to nothing.

## Background

The run `reed-status-bar-cost` measured one call at about 44 ms wall and 58 ms CPU on Neve (20 calls, 2026-12-07),
most of it process start.
With many sessions in flight this is a steady stream of short-lived lym processes,
like the one reed's tmux bars caused before they were pushed from the watchdog.
That run left this command alone: Claude Code invokes it directly, so a tmux option cannot replace it.
Its arbiter ruled finding F5 of round 1 at Code-Bouncer that work on Claude Code's status line is left to a separate task.

## What to do

- Look at whether the usage sampling the command does can run less often or through a cheaper command.
- Where the status line shows run state, read that state from the records the dobby and creel keep.
- The same observation on 2026-12-07 also showed short-lived `lym gate status` processes.
  Reed does not run that verb, so find which loop polls it and cut its cost the same way where it is cheap to do.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - lym-files-background-omits-statusline-cache (class consistency, severity MEDIUM, open in rounds 1)
  - summary-improvement-claim-without-after-figure (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
