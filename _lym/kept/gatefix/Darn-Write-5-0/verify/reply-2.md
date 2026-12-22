Blocked: nothing fixed, no commit, worktree clean.

The failure is not in the code, so no source change can clear it.
`lym gate test --gate darn-guards` could not run: the call's host is the farm, and no farm is connected to the listener.
I ran it twice, with the same result each time:

> gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener

`lym gate status` reports the listener live and `farms: []`.
Its way forward is that the farm connects once `lym gate farm start`, or a gate call while the farm machine answers over SSH, starts its server.
The gate calls reported requesting that start over SSH, and no farm dialled in by the time they returned.
When the start's log on the farm machine names a failed start probe, the cause it names needs fixing there (`lym farm --probe` on the farm lists every cause).

Not run: the `darn-write` gate, since the guard pass could not run.
Neither gate has judged the tree.

Needed from the parent or operator: connect the farm (`septim`), then run the gate again.
