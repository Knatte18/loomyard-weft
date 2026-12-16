---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/connection_test.go:208
    summary: "The two removed 10-second timers also ended a farm send that nobody reads, which farmkit.Receive does not bound, so such a break now hangs to the binary's timeout; no Loosened-Check trailer names the removal."
    fix: "In internal/farmserve/connection_test.go restore both timers. In TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads, directly after `c.requestLease(lease)` (line 208), and in TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult, directly after `c := connectionOn(farmEnd, &machine{})` (line 364), add the lines `stop := time.AfterFunc(10*time.Second, func() { callerEnd.Close() })` and `defer stop.Stop()`, under the comment `// An answer nobody reads fails the test at this bound instead of hanging it.` that TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits already carries. Keep receiveEach on farmkit.Receive. In _lym/landing/summary.md drop the bullet that says two tests in internal/farmserve/connection_test.go lose their own timers."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/farmwire/conn_test.go:440
    summary: "TestMux still waits without a bound, at lines 440 and 446, for frames that mux.Serve reads through a bare Receive, so a frame the mux drops hangs the test to the binary's timeout."
    fix: "In TestMux of internal/farmwire/conn_test.go add a local function `next := func() string` that calls t.Helper and selects on `delivered`, returning what it yields, and on `time.After(time.Minute)`, calling t.Fatal with a message that the mux delivered no frame within a minute, and then returns an empty string. Replace both `<-delivered` receives (lines 440 and 446) with `next()`. The `time` package is already imported there."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/testkit/farmkit/receive_test.go:93
    summary: "The test of the bound waits on a bare `<-finished`, so when the bound breaks its heartbeat row hangs to the binary's timeout instead of failing."
    fix: "In TestReceive of internal/testkit/farmkit/receive_test.go replace `<-finished` (line 93) with a select on `finished` and on `time.After(2 * time.Minute)`, whose second case calls t.Fatal with a message that the read outlasted its bound. Two minutes lies past the one-minute bound of the other two rows, so a read that ends at its own bound is still judged by the row's assertions. The cleanup of connectedEnds then closes both ends and ends the reading goroutine."
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/serve_test.go:80
    summary: "pipeDial bounds only the answer's reads, so an answer whose Send meets a farm that stopped reading still blocks forever."
    fix: "In pipeDial of internal/farmserve/serve_test.go call `callerEnd.SetDeadline(time.Now().Add(time.Minute))` in place of SetReadDeadline, and change the doc comment's third sentence to say that an answer's reads and writes fail a minute after its dial, so a farm that never sends a frame, or stops reading, loses the connection."
---

The diff does what the board entry asks.
`farmkit.Receive` bounds a test's frame read and names the cause, and the similar helpers in the three farm packages and `internal/gatecli` are bounded too.
The question of an earlier kill in the test runner is considered, and the change description records the answer with its reason.
`lym gate test --tier 0` over `internal/farmserve`, `internal/farmlisten`, `internal/farmwire` and `internal/testkit/farmkit` passed, with 578 passed, none failed and 32 skipped.
The `tier1` test changed in `internal/gatecli` was read, not run.

### [MEDIUM] Two removed timers also bounded a blocked send
**Location:** `internal/farmserve/connection_test.go:208`, and `:366`
**Issue:** Each removed timer closed `callerEnd` after 10 seconds, which ended a blocked read and a blocked farm send alike.
`farmkit.Receive` bounds only the time the test spends inside that read.
A `net.Pipe` write waits for its reader, and `Conn.write` sets no deadline.

- In `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`, `c.dialer.running.Wait()` follows the only read.
  A break that sends a second lease answer blocks inside `running`, and the wait never returns.
- In `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`, a `startRun` that sends on its own goroutine blocks at line 366, before the read starts.
  The comments in `connection.go` name this hazard: "Sent aside, since a send can block on the peer."

The diff keeps the same guard in the sibling test, for the same read-then-wait shape.
The removal loosens a limit that existed at the review base, and no `Loosened-Check:` trailer names it.
The change description's claim that `farmkit.Receive` replaces the timers holds for reads alone.

### [LOW] TestMux still waits without a bound
**Location:** `internal/farmwire/conn_test.go:440`, and `:446`
**Issue:** `mux.Serve` reads with a bare `Conn.Receive`, and both ends run `DefaultTiming`, so heartbeats keep the connection open.
A frame the mux drops leaves the test on `<-delivered` until the binary's timeout, which is the wait the board entry describes.
The change description says the tests whose background loops keep the bare `Receive` "bound their own waits or close the connection".
This test closes the connection only after these waits.

### [LOW] The test of the bound has no bound of its own
**Location:** `internal/testkit/farmkit/receive_test.go:93`
**Issue:** The first row's peer sends a heartbeat every millisecond and nothing else.
When `receiveWithin` stops closing the connection at its bound, the read never ends, `finished` never closes and the row hangs to the binary's timeout.
The test then shows the break it exists to catch only as the hang this change removes.

### [NIT] pipeDial leaves an answer's writes unbounded
**Location:** `internal/farmserve/serve_test.go:80`
**Issue:** `sendsCandidates` and `provisions` send a frame after they read the Hello.
A farm that stops reading leaves that `Send` blocked on the pipe, where the read deadline never acts.
The doc comment claims only reads, so it is accurate as it stands.

## Focus verdicts

- **The read deadline in `pipeDial`.**
  It stays in force.
  Neither `farmwire.Handshake` nor `Conn` sets a deadline on the connection; both bound a silent peer with a timer and `Close`.
  The doc comment says what happens to a read.
  F4 covers the writes.
- **The remaining bare `Receive` calls.**
  Each runs on a background goroutine.
  The tests that wait on one do so through `awaited`, `outcomeOf` or `offerUntilFetched`, or close the peer first.
  The one wait that does neither is F2, whose read sits in `mux.Serve`.
- **The waits that depend on those reads.**
  `awaitHello` is bounded, also with a nil `done`, whose case never fires.
  The `<-done` receives after `cancel()` wait for `Run` to honour its context, not for a frame.
  The unbounded ones are F2 and F3, and the `running.Wait()` of F1.
- **The removed timers and the changed assertion.**
  The timers covered a blocked send, which is F1.
  The `internal/gatecli` assertion still tells a closed connection from a timeout, since `farmkit.Receive` fails the test on a timeout itself.
- **The timer logic in `receive.go`.**
  It misses no timeout: an expired timer and a silent peer's `os.ErrDeadlineExceeded` both reach `Fatalf`.
  It can name a timeout wrongly only for a frame that arrives in the instant the minute ends.
  Every caller of `Receive` runs on its test's own goroutine, and the doc comment matches each path.

## Rejected

- `farmkit.Receive` breaks the rule in `pattern/PATTERN-test-isolation.md` that a kit asserts nothing beyond `t.Fatalf` on its own setup: it fails only a wait that expired and returns every other result for the test to judge, as `WaitState` in the same kit does, and the board entry asks for that failure.
- The dropped `os.ErrDeadlineExceeded` clause in `internal/gatecli/farm_integration_linux_test.go` is a loosened check: `receiveWithin` holds the same check and fails the test on it.
- A minute is not the "short default deadline" the entry asks for: it is the bound the kit's other waits use, and `pattern/PATTERN-test-speed.md` asks for a deadline that a loaded machine does not reach.
