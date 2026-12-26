# Give recurring notes a type of their own, chore, with handle letter C

`chore-note-type` · Task · enhancement, board · running · Code-Burler-Review

Operator decision (2026-12-26): a recurring note must not stand on the board as an ordinary `enhancement` note.
It gets a type of its own.

Today a note with `recur` keeps the type label it was filed with, so it takes that type's handle letter and stands in that type's group.
It then looks like an idea that nobody has triaged, though the board files a released task from it each period.

## What to build, for every hub

- **Type.** A built-in note type `chore`, handle letter C, beside the built-in types `user` and `dossier`.
  A note with `recur` is a chore, and a chore always has a `recur`.
  Treat a hub whose own type label already takes the letter C the way the other built-in types treat such a clash.
- **Move of what exists.** A note that has `recur` under another type label becomes a chore by itself, with no hand edit.
  It keeps its slug, body, `recur` and `recur_filed`, so the move files no extra task.
- **Group.** Chores stand in a group of their own, last among the notes, in `lym board list --text`, the rendered README and the hub view's board.
- **Line.** A chore's line gives its period, when it last filed a task and when it files the next, such as
  `weekly, last 2026-12-26, next 2026-12-28`.
  `recur_filed` holds only the period's key, so store the date of a filing where that is needed.
- **Filed tasks.** They run as today, with the same recipe and profile rules, and name the chore they came from on their entry.
- **Triage.** Triage and the sweeps leave chores alone, as they leave recurring notes alone now.
- **Texts.** `lym board entry-types`, `lym board policy notes`, the `ly:board` skill and `lym heddle glossary` name the type where they list types.

Who may set `recur` stays as it is.
