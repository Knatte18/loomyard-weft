# Root-driven beam keeps opening a console window for its own worktree

`root-beam-no-console-window` · Task · bug, reed, termwindow, pawl · running · Code-Burler-Review

Imported from [issue #462](https://github.com/Knatte18/loomyard/issues/462).

## Seen

A root-driven beam opens a desktop console window for its own reed session, again and again, though nobody works in that session.

- `lym beam create models-bugfix-1` printed `root_driven: true`.
  `lym beam status` lists only `dobby prime`, with the beam's pawl run in `Beam-Await` under it, and no orch of its own.
- The beam's worktree layer sets `window_placement: next`.
- Console windows keep popping up for the beam's worktree while its tasks run, and they must be closed by hand.

## Expected

A root-driven beam has no orch or dobby of its own: the prime's orch drives it, and its tasks' windows follow their own placement.
Its worktree needs no console window, so lym opens none for it,
unless the operator asks for one with `lym reed window` or `lym reed attach`.

## Idea

Skip the automatic window for a root-driven beam's own worktree,
or give `window_placement` a value that means no window and make it the default for a root-driven beam.
