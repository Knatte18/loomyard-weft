# Carry the board's post-save render warning in write results

`board-raddle-wai-followup-38217f` · Task · enhancement, board

Depends on: [`gate-farm-first`](design-gate-farm-first.md)

When RenderToDisk fails after a board write has saved, boardCriticalSectionRollingBack now logs a warning through logger.Warn and returns the result. A lym board caller reading JSON output gets no `warning` key, and Go callers such as the web server get nothing. Carrying the warning in the write reports (for example WriteReport and PromoteResult) and printing it under the board CLI's existing `warning` key would change every write method's return path. That is wider than the task that added the warning, so the ruling left it out.

The arbiter of run board-raddle-wait-render-warn left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap: the logger.Warn on stderr and in the trace for a saved write whose render failed meets the goal's render warning. The run's next round keeps it as it stands and does not build the warning into write reports.
