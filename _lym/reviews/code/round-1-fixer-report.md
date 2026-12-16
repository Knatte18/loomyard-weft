---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Both timers are restored, but the proposed form alone lets the capped-lease tests pass on a blocked send: the close frees the send, running.Wait() returns and the assertions hold. Each test with that wait now also fails when its timer fired. In TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads the timer is armed before c.requestLease rather than after it, so a send blocking inside that call is bounded too."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- **F1**, `internal/farmserve/connection_test.go`: restored the 10-second timers in `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads` and `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`.
  The first, and its sibling `TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits`, now fail when the timer fired.
  Dropped the change description's bullet about the removed timers.
  Red-checked:
  - `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`, with `startRun` sending the run end synchronously: failed on a read of the closed pipe after 10 seconds.
  - `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`, with `answerLease` sending its answer twice: both rows failed with "a send stayed blocked".
  - `TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits`, with run 7's answer sent twice: failed with the same message.
- **F2**, `internal/farmwire/conn_test.go`: `TestMux` waits for each delivery through `next`, bounded at a minute.
  Red-checked with `Mux.Serve` dropping the candidates frame: failed with "the mux delivered no frame within a minute".
- **F3**, `internal/testkit/farmkit/receive_test.go`: `TestReceive` waits for the read with a two-minute bound.
  Red-checked with `receiveWithin` not closing the connection at its bound: the heartbeat row failed with "the read outlasted its bound".
- **F4**, `internal/farmserve/serve_test.go`: `pipeDial` sets a read and write deadline, and its doc comment says so.
  It changes no assertion, so it was not red-checked.
  The change description's "read deadline" is now "deadline".

Gate: `lym gate test --guards` passed over the changed packages.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (the capped-lease sibling passes on a send nobody reads): fixed as proposed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
