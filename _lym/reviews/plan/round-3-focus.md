---
round: 3
focus:
  - "Card 5 (_lym/plan/05-boardengine-push-replay-flow.md): which flow rows run as parallel subtests and which run serially? Check every row that registers a stand-in board replayer or captures the process logger (today TestBoltReplay_UnderAReplacedBoardReplayer's three steps, whose serial reason is stated at internal/boardengine/boltreplay_integration_test.go:272-273) against PATTERN-test-speed's rule for process-global state, and check that the serial rows keep the order their runInOrder steps need."
  - "Any card changed since the last review that moves tests into a table or flow with parallel subtests: does each row that touches process-global state (a package-level registry, the process logger, environment, working directory) stay outside the parallel group?"
---
