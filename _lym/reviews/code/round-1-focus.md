---
round: 1
focus:
  - "internal/runproc/end.go and notice.go: for every way an end sequence can signal a step loop (own record, descendant of another record, process-group signal, SIGKILL pass, QuitRecord and the other End* entry points, a loop whose Register failed), does the loop find a notice under the owner and pid/start-time that EndedBy reads in loomcli/looparm.go and battencli/looparm.go, and can a signal lym sent be marked as from outside lym?"
  - "Which lym paths stop a loop without going through runproc's end sequence (job or cgroup teardown, memory cap, hub or driver restart, update, tests reaching live processes), and does each halt then name a true sender, as the record's Goal and its deliberate-stop decision ask?"
  - "internal/runproc/end.go and notice.go: is a notice ordered and durable enough to be read by the signalled process, including repeated passes, concurrent ends, List pruning or Remove racing the read, and left-over notice or lock files that other readers of the owner directory would see?"
  - "internal/shedverbs/loopwait.go deadLoopStop: trace deliberate-stop through every dead-loop path (teardown loop ID, exit before the pid record, busy retry, failed status write, a later invocation reading the loop log). Does each classify consistently with the record's decision, including keeping the state failed with no driver restart?"
  - "Does the halt for a signal from outside lym actually carry the sender clause into what the operator reads (status reason, loop.detail, halt note), as the record's decision words it?"
  - "Which consumers of the cause loop-exited, the anomaly kind interrupted-stop or the loop envelope keys (drivers, skills, stencils, docs, way-forward text from interruptedError, batten's own halt handling) need to know loop-ended-by-lym, deliberate_stop or deliberate-stop?"
  - "cmd/lym/filelength_test.go and the battencli arm.go/looparm.go split: what did the ratchet change do, and does it loosen any check?"
  - "internal/runproc/end_test.go and internal/shedverbs tests: after the edits, do the tests still check what their names and comments say, and is the path from a real end sequence to a deliberate-stop halt covered?"
---
Seeded from the decision record and the committed diff since 4bdfda73c555507e86f677f0f7394d64318f8f5c. No round has been judged yet, so these are places to look, not findings.
