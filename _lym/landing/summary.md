# PrimeOfHub skips a checkout in the hub with no records sibling

`hubgeom.PrimeOfHub` read the hub directory in name order and returned the main worktree of the first child that resolved as a git worktree.
A standalone clone kept in the hub directory is its own main worktree.
When its name sorted before the prime's, it was taken for the prime,
and every hub-wide verb that resolves a hub path, such as `lym machine start`, then failed on the records sibling the clone does not have.

`PrimeOfHub` now asks only a child whose records sibling directory stands beside it, so a foreign checkout is skipped.
It reads every such child instead of stopping at the first.
When they name more than one prime worktree, it refuses with an error that names each of them and the way forward,
instead of picking one by name order.

## Design decisions

- The test for "a worktree of this hub" is the records sibling alone.
  Every worktree a hub makes has one in both the one-repository and two-repository layouts, so the test holds offline and needs no extra input.
  The machine's hub registry records the GitHub repository the hub works on,
  but a frozen clone of that same repository kept in its own hub would match it, so checking the registry would not skip the case seen.
  `PrimeOfHub`'s signature therefore stays as it is, and none of its callers change.
- A records sibling directory is itself a git worktree, but it has no records sibling of its own, so the new test skips it too.
- Reading every child costs one in-process worktree listing per worktree of the hub, where the old code stopped at the first.

## Tests

`TestGeometryOverRealHub` in `internal/hubgeom` gains a step.
It clones the hub's code repository into the hub directory under a name that sorts first and checks that `PrimeOfHub` still returns the hub's prime.
It then gives the clone a records sibling directory and checks that the error names both primes.
The step undoes both before the next step runs.

## Merge danger

**Door:** two-way
**Blast radius:** hubgeom
