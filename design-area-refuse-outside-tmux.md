# Landlock area: refuse a tmux server that runs outside the area's domain

`area-refuse-outside-tmux` · Note · enhancement, reed

Imported from [issue #354](https://github.com/Knatte18/loomyard/issues/354).

## Seen

`docs/research/platform/landlock-area-2026-11-23.md` puts the Landlock domain on the hub's tmux server: `lym area exec -- tmux ...` restricts itself, then execs tmux, and every pane inherits.
The panes are children of the tmux server, not of lym, so the domain they get is the one the server was started in.

`ensureServerAndSessionLocked` in `internal/reedengine/lifecycle.go` returns early when the session is up and usable (`if up { if usable { return false, nil, nil } ...`).
So when a hub's tmux server already runs outside a domain, for example one started by `lym s`, an older lym or a VS Code terminal, a later start with the area on reuses it.
Every pane of that server is unrestricted, and nothing says so.
The same holds for a server that outlives an edit of the allow-list file.

## Idea

- `lym area start` refuses when the hub's tmux socket answers and the server is not the area's own, and names the way forward: stop the server, then start the area.
- Every verb that reaches the hub's server with the area on (`reed attach`, window open, strand spawn) checks first that the server is the area's, and refuses with the same way forward when it is not.
- The check cannot read a Landlock domain from `/proc` that the research knows of.
  Ask the server instead: the boot writes a marker only the area's wrapper can set (a server option or an environment variable that tmux holds), plus a self-check verb run in a pane that tries one denied write and reports.
- The research's recommendation list has no task for this; it belongs with "One domain per hub".
