# Gate fixer reply

Nothing fixed, nothing changed or committed: the listed failure is not in the code.

## Left

- The guard pass's `tier0` call: the call's host is the farm, and no listed peer can take it (`septim`: "no farm is connected to the farm listener").
  `lym gate test --gate darn-guards` fails the same way on a re-run.
  `lym gate test --gate darn-write` also fails the same way, on `tier1`, so no test ran in either call.
- `lym gate status` reports the farm listener live with no farm connected.
  Each gate call logged a start of the farm's server over SSH, and no farm had dialled in by the time the call ended.

## Way forward

This is for the operator or `ly:orch`: bring the farm up (`lym gate farm start`).
If its start log on the farm machine names a failed start probe, `lym farm --probe` there lists every cause.
Then run the gate again.
