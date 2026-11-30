# githubclient: remove the load race from the held-deadline test

`TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease` failed once with `context deadline exceeded` and `hits = 0`,
then passed on rerun.
The fault was in the test: a held request had a 50 ms caller deadline and client timeout
in which to reach a loopback server after the pause lifted, and a loaded machine could spend that before it got there.
Only the test file changes; the transport's production code is the same.

The test now checks the deadline each request goes out under, instead of inferring it from which short timeout fires:

- A recording inner transport captures the request's deadline, and the subtests that check a deadline assert on it.
  The `testing/synctest` subtest below checks when the call ends instead.
- The pause gate's `Now` seam reports a hold as one minute, and the client timeout is one hour,
  so a held request has a minute after the release to reach the server.
- The test no longer sleeps in real time.

## Design decisions

- The rule that a caller deadline passing during the hold does not cancel the held call has its own subtest,
  "a held call whose caller deadline passed during the hold is ended only by the moved deadline".
  It runs under `testing/synctest` and reaches no server.
  It requires the call to end with `context.DeadlineExceeded` exactly at the moved deadline,
  so a cancellation set off by the passed deadline runs first and fails it.
- That subtest replaces "cancelled after its own deadline passed during the hold waits for the moved deadline",
  which needed a window short enough to wait out in real time.
- The client timeout running from the release is now a subtest of its own, bounded from both sides:
  no earlier than the release plus the timeout, and no later than the call's return plus the timeout.
- The unheld call and the call admitted before the pause now succeed and must go out under exactly the caller's deadline,
  where they used to wait for a deadline error.

## To check by hand

- In `internal/githubclient/githubclient_test.go`, the rule that a caller deadline passing does not cancel a held call
  must not rest on a race alone.
  The `testing/synctest` subtest above is meant to settle this;
  check it against the `context.AfterFunc` filter in `requestContext` in `internal/githubclient/transport.go`.
- No test fails deterministically on the old code, since the failure depended on machine load.

## Merge danger

**Door:** two-way
**Blast radius:** githubclient
