# Area grant list sits where the area can write it

`area-grants-inside-writable` · Note · bug, config

## What was seen (2026-12-08)

The operator's rule for the area: once the area starts lym under Landlock, lym itself can never widen what it may reach;
only the operator adds to the grant list, from outside.

Landlock holds the first half: a restricted process and its children can only narrow their domain.
The second half looks open.
The grant list `area.grants` lives in the hub-wide config module `area` (`internal/areaengine/config.go`),
whose files sit in the hub, which every area session may write.
`lym area start`, run from a host shell, reads that list and grants it at the area's next start.
`checkStartInputs` (`internal/areacli/start.go`) refuses a write grant that reaches a host input,
but nothing found refuses a read, exec or connect grant an agent inside wrote into the hub's config.
So a session inside could widen the next area by editing a file it may write.

## Idea

- Check the finding first: whether any part of the start already refuses or flags grants changed from inside.
- If none does, keep the grant list where the area cannot write it, such as beside the area file in lym's per-user config,
  written only by `lym config area` from a host shell, and have `lym area start` read it only from there.
- This carries over unchanged when the area runs through tenter (E3 `area-to-tenter`): lym's supervisor, outside the area,
  reads the list and hands it to tenter.
