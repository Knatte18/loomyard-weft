# Hold the hub view tests' port bound across a server restart

`TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` failed when another process took the server's port during a restart.
The test ends one server and expects the next to serve on the same port, which stood unbound in between.
With the port taken, the next server correctly falls back to a free one, and the test read that as a failure.

`hubview.Options` gets a `Listen` function that opens the server's listener.
Nil is `net.Listen`, and `lym view` leaves it nil, so its behavior does not change.

The test passes a `Listen` that keeps the port bound until the test ends, so no other process can take it.
Closing the server's listener ends its `Accept` calls without letting go of the port.

Design decisions:

- The test still proves what it did about the restart.
  The next server must ask for the earlier port to get it.
  While the earlier server's listener is open the request is refused, so a server that leaves its listener open still fails the test.
- `FailedReexecEndsTheServerAndAKeptIdentityServesAgain` freed and rebound its port the same way, and holds it the same way now.
- Retrying the restart was the alternative without a new option.
  It would only make the failure rarer, and could hide a server that keeps its port only some of the time.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
