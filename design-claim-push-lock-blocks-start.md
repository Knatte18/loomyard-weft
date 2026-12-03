# A run claim blocks when another run start holds the board lock

`claim-push-lock-blocks-start` · Task · bug, batten, board · running · Code-Burler-Review

## Seen (2026-12-03)

Two runs released together blocked at Worktree-Create twice today, each time on the second run's claim:
`battencli: claim the board entry of "<slug>": board: the claim was committed and its push was refused: board: a held board lock deferred the push of the commit`.
The other run's start held the board lock at that moment.
The claim commit was already made, so a hand `lym batten run <slug>` went on at once both times.

## Idea

Treat a claim whose push a held board lock deferred as committed and go on, letting the board's own push carry it,
or wait for the lock and retry the push inside the row, so a run that starts beside another does not block.
