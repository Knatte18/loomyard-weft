# Stop reed status bars starting a lym process on every refresh

`reed-status-bar-cost` · Task · bug, reed · draft

## What was seen (2026-12-07)

On Neve, with about eight runs in flight, `ps` showed a steady stream of short-lived lym processes started by reed's tmux status bars:
`lym claude statusline`, `lym beam autonomy-bar`, `lym slack bar`, `lym fabric sync-status` and `lym gate status`.
Each one took 50 to 130 % of a core for its short life, and 118 lym processes ran at once.
Typing lagged badly in reed's panes, while Claude Code in Bash, Konsole and a plain tmux without reed did not lag (operator, 2026-12-07).

## Idea

Make a status-bar refresh cost close to nothing:

- Measure first what one call of each bar command spends its time on: process start, config and hub loading, git, board or creel reads.
- Compute each bar's text once per hub in a process that already runs, such as the dobby or the creel daemon,
  and have tmux read the stored text, so a refresh starts no lym process.
- Refresh a bar only when its source changes, or at a much longer interval, never once per pane per tick.
- Report the load before and after with the same number of runs.
