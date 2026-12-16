# Fail a farm test within a minute when an awaited frame never comes

Tests of the farm listener and the farm server play one end of the connection themselves and read frames with `Conn.Receive`.
That read skips heartbeats, and each heartbeat restarts the connection's silence bound.
A row that waited for a frame the peer never sent therefore hung until the test binary's timeout.

`farmkit.Receive` now reads one frame for such a test.
It fails the test with a message naming the bound when no frame arrives within a minute.
It returns every other error, such as a closed connection, so a test can still assert on it.

- The reads on the test's own goroutine in `internal/farmlisten`, `internal/farmserve` and `internal/gatecli` go through it.
  A row that expects a closed connection now fails on a timeout instead of taking the timeout for the close.
- The in-memory callers in `internal/farmserve/serve_test.go` read in goroutines of their own.
  Their pipe end gets a read deadline of a minute, and one helper, `awaitHello`, bounds each wait for the Hello they read.
- The background read in `internal/farmwire/conn_test.go` gets the same bound.
- Two listener rows that read a raw TCP connection set a deadline on it.
- Two tests in `internal/farmserve/connection_test.go` lose their own timers, which `farmkit.Receive` replaces.

A new test in `internal/testkit/farmkit` covers a peer that sends only heartbeats, a frame that arrives and a connection that closes.

## Design decisions

- The bound is a minute, as for the other waits of `farmkit`.
  Only a failing test reaches it, and a shorter one could fail a working test on a loaded machine.
- Background loops that read until the connection closes keep the bare `Receive`.
  They wait for no particular frame, and the tests that use them bound their own waits or close the connection.
- The test runner does not end a test binary early for printing nothing.
  A healthy run is also silent while it compiles or while a long test runs, so silence does not tell a hung binary from a working one.

## Merge danger

**Door:** two-way
**Blast radius:** tests
