---
round: 2
focus:
  - "In `readRunningStalls` (internal/dobbyengine/runstall.go), follow a recorded row-overrun stall, chased and not yet chased, through ticks that find the run at work, not at work and unread: can the same row episode be chased, or get a piecer, more than once, and can a stall be kept past the row it names?"
  - "In internal/dobbyengine/runnotice.go and internal/battencli/wire.go, which session states, causes and live waits count as work that holds the row-overrun stall off, and does each match the board entry? Can one that never ends hold the stall off for good?"
  - "On the paths in `noticeCondition` that return before the agents and the wait are read (driver dead, driver start grace), what does the row-overrun judgement see, and can it open a stall while the run's work is live?"
  - "Do the tests in internal/dobbyengine/runstall_test.go fail when the keep of a recorded row-overrun stall, on a failed read or while at work, is broken?"
  - "Do the comments, log texts, internal/dobbyengine/doc.go, `overrunWayForward`, the orch's chase text and _lym/landing/summary.md describe the row-overrun stall's behaviour as the code has it?"
---
