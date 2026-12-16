```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Decisions** (the record has no `Added after Discussion` entries)
- G1: give the fake farm end's `Receive` a short default deadline that fails the row with a clear message.
- G2: do the same for any similar test connection helper.
- G3: consider whether `lym gate test` should kill a silent test binary before 20 minutes.

**Changes, each with the decision it traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `farmkit/receive.go`: `Receive`, `receiveWithin`, one-minute bound | G1 |
| 2 | `farmlisten` `update_test.go`, `run_test.go` and `provision_test.go` read through `farmkit.Receive` | G1 |
| 3 | `farmserve` `receiveEach` and `release_test.go` read through it (caller ends) | G2 |
| 4 | Two 10 s `AfterFunc` timers removed and one comment reworded in `farmserve/connection_test.go` | forced by 3, which replaces them for reads |
| 5 | `pipeDial` read deadline and `awaitHello` in `serve_test.go` | G2 |
| 6 | Background `receive` in `farmwire/conn_test.go` gets a bound | G2 |
| 7 | `SetDeadline` on two raw TCP rows in `farmlisten/run_test.go` | G2 |
| 8 | The flipped-byte read in `gatecli/farm_integration_linux_test.go` uses `farmkit.Receive`; its `os.ErrDeadlineExceeded` check is dropped | G1; the check moves into `receiveWithin`, which fails on that error |
| 9 | `farmkit` `receive_test.go`, `export_test.go` and `testmain_test.go` | forced by 1 (its test, and the `TestMain` that PATTERN-test-isolation requires) |
| 10 | `farmkit.go` package doc and `docs/overview.md` line | forced by 1 |

**Decisions, each with the changes that build it**
- G1: 1, 2, 8. "Short" is met by a minute, the bound `farmkit`'s other waits use. The message names the bound and says the peer never sent the frame.
- G2: 3, 5, 6, 7, with one wait left out (finding 1).
- G3: no code. The entry asks only to consider it, and the "Design decisions" section of `_lym/landing/summary.md` records the answer and its reason. Built as asked.

No change is unrequested scope.

**Findings**

1. LOW, `scope`, `internal/farmwire/conn_test.go:440` (also `:446`)
   - Summary: `TestMux` waits on a bare `<-delivered` for frames read by `mux.Serve`, so a frame that is never delivered still hangs the test until the binary's timeout.
   - Evidence:
     - `internal/farmwire/conn_test.go:427` starts `mux.Serve` in the background, and lines 440 and 446 receive from `delivered` with no bound.
     - `internal/farmwire/mux.go:48` reads with a bare `conn.Receive()`.
     - Both ends run `DefaultTiming` (`conn_test.go:418`), so heartbeats keep the connection open. This is the wait the entry describes.
     - The file's other frame waits go through `receive`, which the diff bounded (`conn_test.go:109-120`).
     - The summary's claim that tests with background loops "bound their own waits or close the connection" does not hold here, since the close at line 447 comes after these waits.
   - Fix: bound both `<-delivered` receives with a `select` on `time.After(time.Minute)` that calls `t.Fatal` naming the missing delivery.

**Tool calls**
- One grep over the farm, gateslot, gatecli and testkit tests for `net.Dial`, `net.Pipe` and JSON-decoding connection helpers, plus the body of `outcomeOf` in `internal/farmlisten/socket_test.go`. My context lacked a full list of test connection helpers and whether `outcomeOf` is bounded; it is, at a minute.

No throwaway repository created.
