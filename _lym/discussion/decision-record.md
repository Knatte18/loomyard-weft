## Goal

```markdown
## What was seen (2026-12-07)

On Neve, with about eight runs in flight, `ps` showed a steady stream of short-lived lym processes started by reed's tmux status bars:
`lym claude statusline`, `lym beam autonomy-bar`, `lym slack bar`, `lym fabric sync-status` and `lym gate status`.
Each one took 50 to 130 % of a core for its short life, and 118 lym processes ran at once.
Typing lagged badly in reed's panes, while Claude Code in Bash, Konsole and a plain tmux without reed did not lag (operator, 2026-12-07).

## Design

Make a status-bar refresh cost close to nothing:

- Measure first what one call of each bar command spends its time on: process start, config and hub loading, git, board or creel reads.
- Operator decision (2026-12-07): the bars are pushed, never polled.
  reed's watchdog (`lym reed watchdog`, one per hub) computes each bar's text and sets it in tmux variables
  when its source changes; the status line only shows those variables, so a refresh starts no lym process.
  The watchdog reads run state from the records the dobby and creel keep; the dobby keeps to driving runs.
- Report the load before and after with the same number of runs.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-1469d0 -->
- Ruled by arbiter on 2026-12-07, on finding F5, at round 1 at Code-Bouncer of run reed-status-bar-cost: Keep the narrowing to reed's tmux bars. Claude Code's own status line is started by Claude Code and can't be pushed through a tmux option, and no pushed bar shows run state. Work on Claude Code's status line is left to a separate task.
  Follow-up work outside the run, filed as the board note reed-status-bar-followup-1469d0 (Cut the per-refresh cost of Claude Code's status line).
<!-- /lym:ruling arbiter-r1-1469d0 -->

<!-- lym:ruling arbiter-r1-458f2e -->
- Ruled by arbiter on 2026-12-07, on finding F6, at round 1 at Code-Bouncer of run reed-status-bar-cost: Accept the missing after figure for landing. The load with the same number of runs in flight is measured before and after once this binary is installed on the hub. No run agent can take that measurement before the merge.
  Follow-up work outside the run, filed as the board note reed-status-bar-followup-458f2e (Measure hub load before and after the pushed reed status bars).
<!-- /lym:ruling arbiter-r1-458f2e -->

<!-- lym:ruling arbiter-r2-aceae9 -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 2 at Code-Bouncer of run reed-status-bar-cost: Keep the narrowing to reed's tmux bars as ruling arbiter-r1-1469d0 settles it. Claude Code starts its own status line, so a tmux option cannot push it, and that work stays with board note reed-status-bar-followup-1469d0.
<!-- /lym:ruling arbiter-r2-aceae9 -->

<!-- lym:ruling arbiter-r2-aa1f15 -->
- Ruled by arbiter on 2026-12-07, on finding F2, at round 2 at Code-Bouncer of run reed-status-bar-cost: Accept the missing after-load figure as ruling arbiter-r1-458f2e settles it. The figure needs the binary installed on the hub, and board note reed-status-bar-followup-458f2e tracks that measurement.
<!-- /lym:ruling arbiter-r2-aa1f15 -->
