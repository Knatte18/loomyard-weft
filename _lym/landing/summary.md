# Keep the hub view's port bound while its server replaces itself

When its binary is replaced, the hub view server used to close its listener before the exec, and the new process opened the same port again.
In between, any process on the machine could take the port.
The server then fell back to another port, and every open page pointed at the old one.

The listening socket now stays open across the exec.
Right before it, the server duplicates the socket's descriptor without close-on-exec and names it in `LYM_VIEW_LISTENER`, beside `LYM_VIEW_REEXEC`.
The new process serves on that socket and opens no port.
A connection made during the exec waits in the socket's queue instead of being refused.

## Design decisions

- `internal/viewcli` takes the socket over while it builds the server's options, before the server starts any child, and unsets the variable.
  No child of the new process inherits the descriptor or the variable.
- The descriptor is duplicated last before the listener closes, since a child started after that would inherit it.
- When the exec fails, the server closes the duplicate, so the port is free for the next server.
- When the socket cannot be handed on or taken over, the cause is logged and the new process opens its port again, as before.
- Windows replaces no process in place, so it hands no socket on and is unchanged.
- The first replacement from a binary without this change still has the gap, since the old process hands nothing on.
  A replacement by an older binary moves to another port: that binary does not know the variable, and the inherited socket keeps the port bound.

## Tests

The re-exec case of `TestRun` in `internal/hubview` now checks that the port is held at the exec, and that the next server serves on the inherited socket with the same port and token.
The same case then covers the failed exec.
`TestViewHalts_HeaderSwitchesAndInboxActionsAct` in `internal/viewcli` covers the real exec of the built binary unchanged, and its port check no longer depends on the gap.

No by-hand check was made in a browser.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
