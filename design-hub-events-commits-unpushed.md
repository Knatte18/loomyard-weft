# Hub-event commits on the board branch get no pusher, so the dobby's 'not yet on origin' notice repeats every 30 minutes

`hub-events-commits-unpushed` · Note · bug, dobby, board, fabric

Imported from [issue #430](https://github.com/Knatte18/loomyard/issues/430).

Hub pyt (Knatte18/lym-python), prime idle, no runs. The dobby posts 'lym-python: not yet on origin: the board, owed since <time> (30m), no pusher has tried it yet. lym retries only a branch whose pusher retries it, so each other one needs the step its reason names'. Each time, _bolt main is ahead of origin/main only by 'hub events: append' commits (e.g. d559e3d, daa4eab on 2026-12-10). The notice names no step; lym fabric push pushes nothing for it (mutations []), and lym board sync pushes it. 30 minutes later new 'hub events: append' commits are again unpushed and the notice repeats (09:23 CET after a sync at about 08:50). Expected: whatever appends hub events also pushes or schedules a push, and the notice names lym board sync as its way forward.