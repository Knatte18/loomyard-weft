# A paused run gets its window back after a restart, marked paused, with no agent started

`paused-run-window-after-restart` · Note · enhancement, reed, tender

## What was seen

After a machine restart, a paused or held run has no reed session, so it has no window.
On 2026-12-22 six held runs in the loomyard hub were invisible to the operator, who asked where they were.
`lym tender status` lists them only as skipped, with "no reed session".

## Idea

When the hub starts, each paused or held run gets its reed session and window back.
The window is marked as paused and shows the reason of the hold.
No agent is started, and nothing calls a model, before `lym tender resume` lifts the pause.
