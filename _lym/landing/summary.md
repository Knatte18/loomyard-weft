# Bound the reads of fake farm ends in tests so a hung row fails fast

A test that plays one end of a farm connection could wait forever on a frame the other end never sent.
A live peer's heartbeats keep the connection open, so the read never errors, and the row ran to the test binary's 20 minute timeout.
This change gives those reads a one minute deadline that fails the row with a message saying the peer never sent the frame the test waits for.

Closes #470

## What changes

- `internal/testkit/farmkit` gains `Receive(t, conn)`.
  It returns what `conn.Receive` returns and calls `t.Fatalf` when no frame arrives within a minute.
  A closed connection or any other error that is no timeout is returned to the test unchanged, so rows that expect an end of stream still judge it themselves.
- The reads of a `farmwire.Conn` that run on a test's own goroutine, and that nothing else bounds, now go through `farmkit.Receive`:
  `farmlisten` (`provision_test.go`, `run_test.go`, `update_test.go`), `farmserve` (`connection_test.go`, `release_test.go`) and `gatecli` (`farm_integration_linux_test.go`).
- Raw `net.Conn` ends in `farmlisten/run_test.go` get a one minute `SetDeadline`.
  The ends `farmserve/serve_test.go` hands out through `pipeDial` get the same bound at dial time.
- `farmserve/serve_test.go` gains `awaitHello`, which replaces the bare receives from the `hellos` channels and fails after a minute or when `Run` ends first.
  `farmwire/conn_test.go` bounds its background `receive` helper and the `TestMux` delivery waits the same way.
- Some bare `.Receive()` calls remain in `farmlisten` and `farmserve` tests.
  Those in background goroutines cannot use `farmkit.Receive`, which ends the test, and the others were left as they were.
  A row that hangs on one of them still runs to the test binary's timeout.
- `farmkit/receive_test.go` covers the helper over an in-memory connection whose farm end heartbeats every millisecond:
  a peer that only heartbeats fails the test at the bound, a sent frame is returned, and a closed connection is returned as an error.
- `docs/overview.md` notes the new helper in the testkit paragraph.

Production code is untouched.

## Design decisions

- `Receive` bounds a read by closing the connection from a timer, not by setting a read deadline.
  `farmwire.Conn` reads through its heartbeat loop, so a socket deadline would not stop a read that heartbeats keep alive.
  After a timeout the connection is closed, so a test that hits it is over and cannot reuse the end.
- The timeout is detected by whether the timer fired, with `os.ErrDeadlineExceeded` as a second signal.
  The `gatecli` row that used to tell the two apart by that error now treats any error as the closed connection it wants.
- `Receive` ends the test on a timeout, so only the test's own goroutine may call it.
  Helpers that read in a background goroutine, such as `receive` in `farmwire/conn_test.go`, bound the read themselves and report the failure through their channel.
- The deadline is one minute, long enough for a loaded machine, since only a failing test reaches it.

## To check by hand

- `farmserve/connection_test.go`, `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads` and `TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits`:
  the 10 second timer that closes the caller's end now also catches a send nobody reads, since each test asserts after the wait that `stop.Stop()` still succeeds.
  Check that this stricter assertion, which fails a row whose send blocked until the timer closed the connection, is wanted there.
  It may fail a row on a loaded machine where a send is slow to be read.
- Killing a test binary earlier than its 20 minute timeout when it prints no output is not changed here.
  The helper bounds the reads of the farm tests only; a hang elsewhere still runs to the binary timeout.
- No test run is recorded for this description; run the tests of `internal/testkit/farmkit`, `internal/farmlisten`, `internal/farmserve`, `internal/farmwire` and `internal/gatecli`.

## Merge danger

**Door:** two-way
**Blast radius:** testkit
