# Stop reed status bars starting a lym process on every refresh

`reed-status-bar-cost` · Task · bug, reed · running · Code-Burler-Review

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
