# Renew a tented waiter run login from outside every tent

`tented-renew-host-route` · Note · enhancement, shuttle, claude

Depends on: [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md)

## Seen

The tented-token-expiry-restart run renews an expired login by running Claude Code from the process that waits on the run.
When that process runs inside a tent, as a loom-driven producer run does, the renewal cannot store a token,
so such a run gets only the detection and the one notice naming `lym claude login` (ruling by parent, 2026-12-11).

## Idea

A process outside every tent, such as the hub dobby, runs the renewal for a run whose waiting process is tented.
