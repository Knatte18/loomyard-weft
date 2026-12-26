# Keep the view server's port bound while it replaces itself

`lym view serve` closed its listener before it replaced itself with a new binary, and the new process then listened again.
Another process could take the port in between,
so the server moved to another port and every open page pointed at the old one.
On Unix the listening socket now stays open across the exec, and the new process serves on it.

Design decisions:

- The old process duplicates the socket's descriptor without close-on-exec,
  and names it in `LYM_VIEW_LISTENER`, beside `LYM_VIEW_REEXEC`.
  It does so as late as it can before the exec, since a child started from then on would inherit the descriptor.
- The new process takes the socket over with `hubview.InheritListener` and unsets the variable.
  It serves on the socket only when that is on the previous port for its mode, and otherwise closes it and opens a port as before.
- If the socket cannot be kept or named, the server logs it and replaces itself without handing it on.
- Windows replaces no process in place and hands no socket on.

One case to know about, read from the code and not run:
a replacement binary from before this change does not know of the socket it inherits, which stays open and holds the port,
so that server moves to another port.
This applies when the binary of a running server is rolled back, a revert of this change included.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
