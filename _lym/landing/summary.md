# hubreconcile tests: drop the second hub template

The `internal/hubreconcile` tests that used a hub with no pair now copy the same template as the `pair-a` tests,
so the test binary no longer builds a second template for them.
The goal is fewer processes and git calls in the package's tests.
Only `ensure_integration_test.go` changes: `newPrimeOnlyHub` is removed and its callers use `newStaleHub`.

No tests are folded, added or removed, and no production code changes.
The tests this change touches already copy a hub template that is built once, not one built per test,
so they have no per-test build to fold away.

One template build is removed, but each moved test now walks `pair-a` too, which is added work.
The net effect on processes and git calls is unknown.
The moved tests concern the prime alone, and they rely on a pair holding the template's config moving nothing,
as the `staleHub` comment states.

To check by hand: the package's processes, git calls and top-level tests were not measured before and after,
so whether this change cuts cost at all is open until they are.

## Merge danger

**Door:** two-way
**Blast radius:** hubreconcile
