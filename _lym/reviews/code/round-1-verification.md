---
round: 1
entries:
  - key: parallel-test-redirects-process-logger
    status: closed
    finding: F1
    reason: "7dbab9be9 moves the log-capturing step into the serial TestBoltReplay_UnderAReplacedBoardReplayer, which calls logcapture.Capture(t) before runInOrder, and drops Capture and the logger doc line from the parallel TestBoltReplayByEntry; go vet of the package passes."
---
