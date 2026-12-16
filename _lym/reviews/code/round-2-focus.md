---
round: 2
focus:
  - "In internal/farmserve/connection_test.go, TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads and TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult: the diff removed 10-second timers that closed callerEnd. Settle whether any wait or farm send in either test can still block with no bound now that frame reads go through farmkit.Receive, and whether the removal is named by a Loosened-Check trailer."
  - "In internal/farmwire/conn_test.go TestMux and internal/testkit/farmkit/receive_test.go TestReceive: settle whether every wait on a frame delivered by a background goroutine (a bare Conn.Receive in mux.Serve, or a read ended by the helper's own bound) fails the test at a bound instead of hanging to the binary's timeout."
  - "In internal/farmserve/serve_test.go pipeDial: settle whether an answer's writes, as well as its reads, are bounded when the farm stops reading, and whether the doc comment states what is bounded."
---
