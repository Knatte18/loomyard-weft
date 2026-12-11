# Record a window moved by hand as its new home

`window-home-follows-move` · Task · feature, termwindow, dobby · running · Friction-Reflect

## Seen

On OSL-1046 the operator started hub `mo` again from its desktop launcher after a restart.
The prime's window opened on its home desktop B3, but so did the window of beam P2 and the window of P2's task,
though both had stood on B4 before the restart.
The operator had moved P2's window to B4 by hand.

A home is recorded only when lym places a window, and nothing watches a window once its placement ends (`internal/kwinplace`).
A move by hand is therefore never recorded, so P2's home stayed B3.
A task window without a home counts from its parent orch's desktop, so it followed P2 to B3.

## Idea

lym reads now and then where the hub's open windows stand, and records a window that sits on another desktop than its home as homed there.
The next `lym machine start` or retile then puts it back where the operator left it.

- Read the windows on a timer, every few minutes, and on nothing else.
  Operator decision (2026-12-11): no hook before a hibernate or a stop;
  the operator hibernates the machine itself, which keeps the windows where they stand.
- Find each window as the placement finds a parent orch's window: through its tmux clients' process trees, never by title.
- Skip a window while its placement runs, a minimized window, and a worktree whose placement mode is off.
- Record the desktop by id, name and position, as a placement does.
  Each read is one locked write to the hub's places file, so it never races a placement.
- A window that is on no desktop's tile, or on all desktops, keeps its home.
