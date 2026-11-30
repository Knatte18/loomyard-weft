# githubclient: pin held-call deadlines without a race against load

`TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease` failed once in a full verify run and passed on rerun.
Its last subtest reported `context deadline exceeded, hits = 0`: the request never reached the test server.

## Cause

Each subtest that held a request at the pause gate gave it 50 ms after the release to reach a loopback `httptest` server.
That window was both the caller's deadline, moved later by the hold, and the transport's client timeout, which runs from the release.
On a machine busy with a parallel verify run, dialing and scheduling took longer than that, so the request expired before it was sent.
The transport itself behaves as documented, so production code does not change.

## What changes

The test now checks the deadline each request goes out under, not whether the request beats that deadline.

- A recording inner transport reads the deadline from the context of each request it receives,
  then passes the request on to the real loopback server.
- The pause gate's `Now` clock seam reports every hold as exactly one minute, and the client timeout is one hour.
  A held request then has a minute after the release to reach the server, and the expected deadline is an exact value.
- The hold seam waits for the caller's context to end before it releases, so "the deadline passed during the hold" is a fact the test sets up, not one it relies on timing for.
- No real `time.Sleep` remains in the test.

Subtests after the change:

| Subtest | Asserts |
|---|---|
| a call whose deadline passed during the hold goes out with it moved by the hold | success, one hit, sent deadline = caller deadline + one minute |
| a held call's client timeout runs from the release | success, sent deadline no earlier than release + one hour |
| an unheld call keeps its deadline | success, no hold, sent deadline = caller deadline |
| a call admitted before the pause is neither held nor extended | success, no hold, sent deadline = caller deadline |
| cancelled during the hold sends nothing | `context.Canceled`, no hit |
| cancelled after release ends the call | `context.Canceled` |

## Design decisions

- The old subtest "cancelled after its own deadline passed during the hold waits for the moved deadline" is folded into the first row.
  Once a context's deadline has passed, a later cancel leaves its error as `DeadlineExceeded`.
  So the old subtest pinned the same rule as the first row: a request whose caller deadline passed during the hold still goes out.
  The first row checks the moved deadline as an exact value, so the test no longer waits it out.
- "Client timeout runs from the release" is now its own row.
  The old first subtest checked it only implicitly, through a 50 ms timeout shorter than the hold.
- A test that fails before the fix and passes after it cannot be written:
  the defect was the old test's 50 ms window racing machine load, and production code did not change.

## Merge danger

**Door:** two-way
**Blast radius:** githubclient
