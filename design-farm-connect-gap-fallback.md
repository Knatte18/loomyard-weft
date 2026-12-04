# A --host farm call falls back while septim reconnects minutes later

`farm-connect-gap-fallback` · Task · bug, farm, gate · running · Code-Burler-Review

## Seen (2026-12-04)

Two `--host farm` calls fell back to Neve with "no farm is connected to the farm listener":
`farm-csharp-offline-proof`'s first call on the lym-csharp hub at 11:14Z,
and `gatecli-farm-shared-toolchain`'s base call on the loomyard hub shortly after.
Minutes later `lym gate farm start` in each hub answered "the farm on septim is connected, so nothing was started".
Both calls were proof or measurement calls a run is allowed once, so each fallback cost the run its proof on Septim.

## Idea

Find why septim's farm is not connected at the moment of a call while it is connected minutes later:
a reconnect gap after a listener restart, a production update, or an idle drop.
A `--host farm` call that finds no farm connected could wait a bounded time for one to connect, or start it as `lym gate farm start` does, before it falls back.
