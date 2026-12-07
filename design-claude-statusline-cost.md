# Claude Code's status line starts a lym process on every refresh

`claude-statusline-cost` · Note · enhancement

Every Claude Code session lym launches runs `lym claude statusline` as its status line command, on each status line event and at its refresh interval. One call costs about 44 ms wall and 58 ms CPU on Neve (20 calls, 2026-12-07), most of it process start. With many sessions in flight this is a steady stream of short-lived lym processes, like the one reed's status bar caused before it was pushed from the watchdog.

It is not a tmux bar, so the watchdog push does not reach it: Claude Code itself runs the command. Look at whether the usage sampling it does can run less often or through a cheaper command.

The same observation on 2026-12-07 also showed short-lived `lym gate status` processes; reed does not run that verb, so find which loop polls it.