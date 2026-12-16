```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff `f64ffd1a7..HEAD`. All cases below were traced by reading; I ran no test.

**Functions and branches, with the case run**

`internal/testkit/farmkit/receive.go`
- `receiveWithin`, a frame arrives: `Stop()` is true and err is nil, so the frame is returned. Correct.
- `receiveWithin`, the peer only sends heartbeats: the timer closes the conn, the read fails and `Stop()` is false, so it calls `Fatalf`. Correct.
- `receiveWithin`, a wholly silent peer: `DefaultTiming().Silence` is also a minute, so both bounds race. Either one ends in `Fatalf`, through `Stop()` or `os.ErrDeadlineExceeded`. Correct.
- `receiveWithin`, the peer closes or sends a bad MAC: the error is returned with the timer stopped. Correct.
- `receiveWithin`, a frame arrives in the same instant the timer fires: it reports a timeout although a frame came. The conn is closed by then and this needs a read of exactly a minute, so it is no defect.
- Every caller of `Receive` runs on its own test or subtest goroutine with that subtest's `t`. Correct.

`internal/testkit/farmkit/receive_test.go`
- Heartbeat row: `Goexit` runs the deferred close, so `<-finished` orders the reads of `failure`, `frame` and `err`. Frame and err stay zero, as the row wants. Correct.
- Frame row and close row: a close in the middle of a heartbeat still gives an error that is no timeout. Correct.
- `connectedEnds`, the farm's handshake fails: it sends a nil conn, the caller's handshake fails too, and the test ends in `Fatalf`. Correct.

`internal/farmserve/serve_test.go`
- `pipeDial`, the farm never sends a frame: neither `Handshake` nor `Conn` sets or clears a deadline on the `net.Conn`. They use timers and `Close` (`conn.go:118-160`, `heartbeat.go:59-79`). The one-minute read deadline therefore stays in force, and the read fails through the heartbeats. Correct.
- `pipeDial`, `SetReadDeadline` fails: it can fail only on a closed pipe, which is impossible there. Correct.
- `pipeDial`, a blocked write: not bounded, see F2.
- `awaitHello`, a Hello arrives, `done` yields first, or neither happens: correct.
- `awaitHello`, nil `done`: that select case never fires and the minute bound still applies. Correct.

`internal/farmwire/conn_test.go`
- `receive`, a frame, a bad MAC or an injected silence: the error is unchanged. Correct.
- `receive`, timeout: the error is wrapped and matches neither `ErrBadMAC` nor `os.ErrDeadlineExceeded`, so every asserting caller fails. Correct.
- `receive`, the discarded call at line 376: it ends at cleanup. Correct.

`internal/farmserve/connection_test.go`
- `receiveEach`, timeout or closed conn: correct.
- The two removed 10-second timers, an answer that never comes: `farmkit.Receive` covers it. Correct.
- The two removed timers, a blocked send: no longer bounded, see F1.
- The kept timer, an unread answer: the close frees `running.Wait()`. Correct.

`internal/farmserve/release_test.go:144`
- Connection not closed: the test now fails at the bound. Correct.

`internal/farmlisten` tests
- `raw.SetDeadline` in `APeerThatFailsTheProofIsClosed`: a timeout is not `io.EOF`, so the test fails. Correct.
- `raw.SetDeadline` in the bootstrap rows: `ReadAll` returns the timeout, so the row fails. Each request is a whole 65-byte line, so the listener answers or closes at once and no row waits out its one-minute bound (`bootstrap.go:62-100`). Correct.
- Reads that want an error after `stop()`, `receivePush` and the toolchain loop: a timeout now fails the test instead of passing as a close. Correct.

`internal/gatecli/farm_integration_linux_test.go:358`
- A timeout fails inside `farmkit.Receive`, so `err == nil` still separates a closed connection from a timeout. Correct.

**Findings**

F1
- Severity: LOW. Class: design.
- Location: `internal/farmserve/connection_test.go:208` (also `:366`).
- Summary: the removed 10-second timers also freed a blocked farm send, which `farmkit.Receive` does not bound, so such a break hangs to the binary timeout.
- In `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`:
  - `c.dialer.running.Wait()` at line 214 runs after the only read of `callerEnd`.
  - If a break makes the farm send a second frame, such as a duplicate lease answer, that send blocks on `net.Pipe` inside `running`. `Conn.write` has no deadline.
  - `Wait()` then never returns. Before the diff, the timer closed `callerEnd` after 10 seconds and freed it.
  - The diff keeps this same guard in the sibling test, with the comment "An answer nobody reads fails the test at this bound" (lines 240-242). That test has the same read-then-`Wait()` shape.
- In `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`:
  - A `startRun` that sends on its own goroutine blocks at line 366, before any read starts. The old timer freed it.
  - The code comments guard against exactly that: "Sent aside, since a send can block on the peer."
- Fix: restore both `AfterFunc` and `Stop` pairs, with the comment saying they bound a send nobody reads.
- Evidence: `connection_test.go:208-214`, `:240-242` and `:366-368`; `conn.go` `write`; `connection.go` `startRun`, `queueLease` and `answerLease`.

F2
- Severity: NIT. Class: design.
- Location: `internal/farmserve/serve_test.go:80`.
- Summary: `pipeDial` bounds only reads, so an answer whose `Send` meets a farm that stopped reading still blocks forever.
- `sendsCandidates` (line 142) and `provisions` (line 162) send after the Hello. `net.Pipe` writes wait for a reader, so a farm that never reads again leaves the answer stuck in `Send`, and the read deadline never acts.
- The doc comment claims only reads, so it is accurate.
- Fix: use `callerEnd.SetDeadline`, and say in the comment that reads and writes fail a minute after the dial. No passing answer needs its connection longer than the read deadline already allows.
- Evidence: `serve_test.go:80`, `:142` and `:162`; `conn.go` `write`.

**Tool calls**
1. `internal/farmserve/connection.go:330-760` and the scheduler's function list: the context lacked `startRun`, `queueLease` and `answerLease`, needed to tell whether the sends behind the removed timers run aside.
2. `internal/farmlisten/bootstrap.go` and the `After` default in `serve.go`: the context lacked the listener's bootstrap bounds, needed to check the new one-minute raw deadlines, and the server's redial wait.

I created no throwaway repository.
