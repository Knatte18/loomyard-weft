---
round: 1
focus:
  - "internal/farmserve/serve_test.go pipeDial: does the one-minute SetReadDeadline on callerEnd stay in force once farmwire.Handshake and Conn reads run over that end, or do they set their own read deadline over it? Settle whether an answer waiting for a frame the farm never sends is really bounded, and whether the doc comment says what happens."
  - "Remaining bare Receive() calls in internal/farmlisten, internal/farmserve and internal/farmwire tests: for each, can it wait forever for one particular frame (by the goroutine it runs on and what the test waits on)? Check this against the claim in _lym/landing/summary.md about which reads stay bare, and against the record's request to cover similar test connection helpers."
  - "Waits that depend on those reads (channel receives, done channels, WaitGroups) in the farm tests: is any still unbounded when a frame or a dial never happens, as awaitHello bounds the Hello waits, including its use with a nil done channel?"
  - "Removed 10-second AfterFunc timers in internal/farmserve/connection_test.go and the changed assertion in internal/gatecli/farm_integration_linux_test.go: is every case those guards covered (including a send or write that blocks, not only a read) still failed, and does the assertion still distinguish a closed connection from a timeout?"
  - "internal/testkit/farmkit/receive.go: can the timer-and-Stop logic report a timeout wrongly or miss one, is every caller of Receive on the test's own goroutine, and does its doc comment match what each timeout path does?"
---
The decision record holds only the goal, taken from the board entry. It asks for a default deadline on the fake farm end's Receive and on similar test connection helpers, and asks to consider an earlier kill in `lym gate test`. The summary records a decision not to add that kill.

The focus is on whether the bound actually takes effect on every path the change claims, and on what was left unbounded.
