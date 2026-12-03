# Shuttle: stop typing /color, and the rm guard judges only the rm arguments

`drop-session-color` · Task · enhancement, bug, shuttle, orch

Darn bundle of shuttle work (operator, 2026-12-03: mix everything together for fewer runs).

# Part: drop-session-color

### Seen (operator, 2026-12-03)

lym types `/color <name>` into every claude session it starts, and the orch watcher types it again after each context cycle,
so a `/color` command shows in every session's transcript.
The operator finds it not needed: Reed's status line at the bottom already colour-codes each strand.

### Wanted

lym stops typing the session colour.
The start colour in `internal/shuttleengine` (`typeStartupColor`, `typeColor`, the engines' `ColorSequence`)
and the orch watcher's colour step and reload colour step in `internal/orchengine` go,
with their tests and any config key that only feeds them.
Reed's segment colours in its status line stay.
