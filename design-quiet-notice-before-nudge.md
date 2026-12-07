# The quiet run notice still starts a piecer before the dobby nudge

`quiet-notice-before-nudge` · Note · enhancement

Depends on: [`nudge-reply-read-by-lym`](design-nudge-reply-read-by-lym.md)

## What was seen (2026-12-07)

nudge-reply-read-by-lym has the dobby nudge the agent of an idle or row-overrun stall and read the reply in Go before a piecer takes the chase. At full, the quiet run notice of the same idle episode opens before the idle stall and is still offered to a piecer, which may nudge the agent and read the creel journal as before.

## Idea

Leave the quiet run notice of a run whose idle stall the dobby nudge will take to that nudge, so an idle episode spends no piecer until the nudge has gone unheeded.