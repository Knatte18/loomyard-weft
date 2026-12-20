# Gate fixer reply

Fixed: nothing. No code changed and nothing was committed.

Left: the `tier1` failure, `no listed peer can take tier1: the peer septim: no farm is connected to the farm listener`.
It is a host failure, not a source fault, and no test ran.

- `lym gate test --gate darn-write` failed the same way on both of my re-runs.
  Each reported a start of the farm's server over SSH, after which no farm dialled.
- `lym gate status` shows the listener live and no farm connected.
- `go vet ./cmd/lym ./internal/gitrepo ./internal/gatecli` passes.

Way forward, as `lym gate status` names it: get the farm connected, through `lym gate farm start` or by fixing the failed start probe that the start's log on the farm machine names (`lym farm --probe` there lists every cause).
Then run the gate again.
