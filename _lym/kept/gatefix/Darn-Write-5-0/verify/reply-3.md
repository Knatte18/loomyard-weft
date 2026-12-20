# Gate fixer reply

No code fix and no commit: the failure is in the environment, not in the source, and it is **not fixed**.

## Left: `tier0` has no peer to run on

`gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener`

- `lym gate test --gate darn-write`, run twice, failed both times with this same error.
  Each output says a start of the farm's server over SSH had begun and no farm had dialled since.
- `lym gate status` afterwards showed `farms: []` and the farm `up: false`.
- The same output shows `tier1` carried from an earlier pass of this tree and `tier5` with an empty scope, so neither reports a test failure.

To clear it, a farm has to connect.
`lym gate status` says it does once `lym gate farm start`, or a gate call while the farm machine answers over SSH, starts its server.
When the start's log on the farm machine names a failed start probe, `lym farm --probe` on that machine lists every cause.
Then run the gate again.

The worktree is clean.
