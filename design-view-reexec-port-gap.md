# Keep the view server port open while it replaces itself

`view-reexec-port-gap` · Task · bug, reconcile · running · Code-Burler-Review

## What was seen

`lym view serve` closes its listener before it replaces itself with a new binary, and the new process listens on the same port again.
Between the two, any connection or server on the machine can take the port.
`listenLoopback` in `internal/hubview/run.go` then falls back to another port, and every open page points at the old one.

The tests of `internal/hubview` failed on this gap until they got a `Listen` that holds their ports.
`TestViewHalts_HeaderSwitchesAndInboxActionsAct` in `internal/viewcli` runs the built binary, so its check that the server keeps its port still depends on the gap.
This is read from the code; no failure is known to come from it since that test's other fault was fixed.

## Idea

Hand the listening socket to the new process: leave it open across the exec and name its descriptor in an environment variable beside `LYM_VIEW_REEXEC`.
Windows replaces no process this way and keeps today's path.
