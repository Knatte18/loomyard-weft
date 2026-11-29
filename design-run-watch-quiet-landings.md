# Run watch sends one line per normal landing, not two

`run-watch-quiet-landings` · Task · enhancement, dobby · draft

Depends on: [`dobby-pause-lift-resume`](design-dobby-pause-lift-resume.md)

## Seen

At `beam.run_watch: stops`, the default, the dobby's run watch (`internal/dobbyengine/runwatch.go`) counts a child's shed done and the derived state `landed` as stops.
Each normal landing then mails the orch two lines, `landing` and `landed`, neither asking for any action, and each wakes the orch for a turn.
Before run watch, a landing that succeeded sent nothing unless `beam.land_notice` was on.

## Idea

- At `stops`, a normal landing sends one line, at `landed`, and no line while it is landing.
- A Land or Worktree-Teardown failure, a halt or a pause still sends its line as today.
- At the `unattended` autonomy level the orch still hears of each landing through that one line, so it can follow the runs now and then (operator, 2026-11-28).
