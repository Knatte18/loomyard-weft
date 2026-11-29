---
round: 2
focus:
  - "internal/shuttleengine/deadline.go, watchDeadline, retry of the typed line: sendWithin can wait up to shuttle.send_ready_timeout_s on a session whose turn is running. Is the retry spacing (deadlineLineRetry) measured so that event polling, gate rechecks, watchDialog, watchEditLoops and the liveness check keep running between attempts, on both the failed and the successful path?"
  - "internal/shuttleengine/deadline.go, the time named in the typed line and in the parent notice: the send can be delayed by the idle wait, and observePause moves run.deadline out for pauses and machine sleeps. Is the time each text names true when it reaches its reader, including where it is derived from the difference that stops the run?"
  - "internal/shuttleengine/deadline.go, warning again after run.deadline moves: when a pause or sleep moves the deadline after the line has landed, what resets the watch, and can that reset repeat or drop a parent notice or a typed line, for moves smaller than, equal to and larger than the lead? Do the comments on the watch's fields and the doc paragraphs in internal/shuttleengine/doc.go and internal/darnengine/doc.go describe that behaviour as the code has it?"
  - "internal/shuttleengine/deadline_test.go, TestWait_DeadlineNotice: would a row fail if each of these were broken: the retry spacing check, marking the line typed only after a successful send, the run.covered pause deferral, the second warning after a moved deadline, the empty LimitKey branch of deadlineParentNotice, and the path where the notifier returns an error?"
  - "docs/overview.md, shuttle section's list of notices an autonomous run sends its parent: does it name the deadline notice and the typed line, and does it agree with the behaviour in internal/shuttleengine/deadline.go?"
---

The entries cover the deadline notice's timing, its behaviour when the deadline moves, its test rows and its documentation.
