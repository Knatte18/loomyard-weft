No code changed and nothing committed: the report lists no code failure, and the failure it does list is left.

Left: `no listed peer can take tier0: the peer septim: no farm is connected to the farm listener`.
It is environmental, not a fault in the source: the gate's host is the farm, and no farm was connected.

- `lym gate test --gate darn-guards`, run twice, failed the same way both times.
- `lym gate test --gate darn-write` failed the same way at tier1.

No test ran, so neither gate has judged the tree.

To clear it, the farm machine has to dial the listener.
`lym gate status` says it connects after `lym gate farm start`, or after a gate call starts its server while the farm machine answers over SSH;
when that start's log on the farm machine names a failed start probe, `lym farm --probe` there lists every cause.
