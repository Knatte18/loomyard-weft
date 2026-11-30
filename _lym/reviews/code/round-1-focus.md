---
round: 1
focus:
  - "internal/dobbyengine/passes.go, collectExits, exitsRead and drivePasses: does every exit read in a tick reach pass planning in that tick? Check every caller of collectExits, early returns, runs missing from the listing, and any cap or gate that defers the spawn, and settle what happens to the Advanced trigger in each case."
  - "internal/dobbyengine/passes.go, triggerFor and every site that builds a flight (spawn, parked.go resume, first pass): is 'moved the run on' judged correctly for each kind of pass, including zero historyLen and producer, and a RunView read before the pass's last writes are visible?"
  - "internal/dobbyengine, respawn rate: can any chain of exit, wake and spawn repeat about once a second without progress? Check failed passes, refused continue passes, owned-elsewhere exits, parked-run resumes and a run at Run-Shed whose history grows on a yield, against the other triggers (Start, ChildWrite, battenWrite, Lift) on an exit-woken tick."
  - "internal/dobbyengine/loop.go, awaitWake and sleep: check the reflect.Select case indexing, closed and nil channels, a flight already ended, an exit and the timer or an event ready together, the one-second floor, and what an exit wake does to nextWait, ProbeDue and the probe fallback."
  - "Commit messages of the review range: the amended board entry names a cause and a fix. Settle whether it asks to fix a bug, and if so whether a commit carries the Root-Cause trailer the rubric requires."
  - "_lym/landing/summary.md: check each claim against the diff, including the tests it describes and the Merge danger lines, and apply the rubric's rule on before and after figures to its account of the idle gaps."
  - "Tests (loop_test.go, passes_test.go, pauselift_test.go): which added behaviors have coverage, for example the refused-continue trigger, a failed pass waiting for the probe, a move seen by history length alone, and an exit received by the loop's wait and then read by collectExits? Does the changed pause-lift test still check what its name says?"
  - "internal/dobbyengine/doc.go, comments on changed symbols and pattern/PATTERN-daemon-wakeups.md: do they match the behavior of the code, and does any other doc or spec describing when dobby gives a pass or wakes its loop now disagree with it?"
---

Seed focus for round 1, drawn from the amended board entry and the diff of the review range.
