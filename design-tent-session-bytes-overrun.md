# Tented sessions overrun the 16384 session_bytes budget

`tent-session-bytes-overrun` · Task · bug, shuttle · starting · Worktree-Create

Depends on: [`tent-local-tcp-blocks-vstest`](design-tent-local-tcp-blocks-vstest.md)

The shipped agent policy sets the proxy budget `session_bytes: 16384`.
During run cs-quantity-isnegative on `cs`, tenter reported six `session_bytes` overruns of about 16.7k between 21:09 and 21:10 UTC on 2026-12-18.
The run kept going.
A fix sets the budget from what a tented session sends in a normal run, or names why the overrun is expected and harmless.
