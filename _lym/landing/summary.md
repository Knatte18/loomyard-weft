# Hold the hub view tests' port bound across a server restart

`TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` in `internal/hubview` failed once:
the restarted server did not get its earlier port back.
The test let the first server close the port and expected the second to bind it again,
so another process on the machine could take it in between.
`TestRun/FailedReexecEndsTheServerAndAKeptIdentityServesAgain` depends on its port in the same way.

Both tests now pass the two servers a listener source, `heldPorts`, that keeps each port bound until the test ends.
The server's behavior does not change.

- `hubview.Options` gains a `Listen` field, through which the server opens its listener; nil is `net.Listen`.
- `heldPorts` still refuses an address while the earlier listener on it is open,
  so the tests still require that the first server closed its listener
  and that the second one asked for the same port.
- In these tests, closing a listener ends its `Accept` calls and leaves the socket listening,
  so they do not show that a real close frees the port for a new bind.

The docs record that this acts on next step 5 of the study `docs/research/farm-new-cpu-gate-times.md`.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
