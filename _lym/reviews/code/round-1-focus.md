---
round: 1
focus:
  - "internal/runpusher/holder.go (stderrPath, lockAsHolder, endHolder, keepStalledStderr) with internal/logger/logger.go's stderr sink: one stderr file per target takes appends from every spawned pusher of that target, the takeover's own pusher and lock losers included. Settle whether the mtime test against quitAt, the copy, and the log line naming it hold to the claim that the file carries the stalled holder's goroutine stacks, when another writer appends around the quit or when the holder printed nothing."
  - "internal/runpusher/holder.go lockAsHolder's truncate of the stderr file: settle what survives, and for how long, across successive holders, a second takeover of the same target, a holder that exits or crashes on its own, and a stall long enough for many other starts to append to the file."
  - "endHolder and lockOrTakeOver: trace every path after SIGQUIT (holder exits within the grace, outlives it, QuitRecord or EndRecord errors, the lock stays held or another pusher takes it, the holder is found only through registeredPushers or is not registered) and settle whether ended, stacks and the logged lines are right on each, and whether a captured file is named anywhere when the takeover does not end in this pusher holding the lock."
  - "internal/runproc/end.go quitRecord against end and EndRecord: settle whether its guards (caller and ancestors, start time, Windows, unsupported reads) match the package's end sequence, what happens to the holder's children and process group when the holder alone exits on SIGQUIT before EndRecord runs, and whether the wait adds up correctly over several pids."
  - "Tests of the new behaviour (takeover_integration_test.go, start_test.go, run_test.go, and runproc's tests, which the diff does not touch): settle which of QuitRecord's branches, the stderr wiring in spawnPusher, the truncate on lock and the unchanged-file case in keepStalledStderr a test would fail on if broken."
  - "Prose that describes what changed: runproc/doc.go and pattern/PATTERN-child-processes.md on QuitRecord as a way of ending or of signalling processes, internal/lymdirs/doc.go and dirs.go on what PusherDirName holds, runpusher/doc.go and pattern/PATTERN-pair-remote.md. Settle whether they agree with each other and with the code."
---

The diff is two main commits (`runproc.QuitRecord`, then the stderr file and capture in `runpusher`) and a test-only follow-up.
The answer key's Scope, Decisions and Acceptance criteria sections are empty, so the record's Goal is the measure.
