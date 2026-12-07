# Cut the per-refresh cost of Claude Code's status line

`reed-status-bar-followup-1469d0` · Note · enhancement, claude, reed

Each lym-launched Claude Code session runs `lym claude statusline` on every status-line refresh. The run reed-status-bar-cost measured it at about 44 ms wall time and 58 ms CPU per call, and with many sessions this adds to the stream of short-lived lym processes seen on 2026-12-07. That run pushed reed's tmux bars from the watchdog but left this command alone, because Claude Code invokes it directly and a tmux option cannot replace it. The new task should find a way for this status line to start no lym process on each refresh (or one that costs close to nothing). If it shows run state, it should read that state from the records the dobby and creel keep.

The arbiter of run reed-status-bar-cost left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Keep the narrowing to reed's tmux bars. Claude Code's own status line is started by Claude Code and can't be pushed through a tmux option, and no pushed bar shows run state. Work on Claude Code's status line is left to a separate task.
