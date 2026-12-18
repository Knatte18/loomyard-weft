---
round: 1
focus:
  - "internal/battenshed/innerrun.go (the whole childWait step, not only runningStep) against planPass in internal/dobbyengine/passes.go: list everything a continue pass over a running child observes or acts on (timeouts and budgets, pause requests, asks or mail, dead strands, idle or stuck detection, parent lock, network or hibernate state), and settle for each what still triggers it while ChildDriving suppresses the probe-tick pass."
  - "childDriving in internal/battencli/dobbyreads.go: does 'status reads running and the Go driver lock is held' hold exactly while the child needs no pass? Settle it for every driver kind that can run a child, for a driver that is alive but hung or waiting, and for a driver that dies or releases the lock without a status write."
  - "The parent-lock exception in childDriving: can a lock record naming the run appear, change or clear after the view was read without any trigger that reaches planPass, and does the Pair and slug match used by runLockRecord cover every record the idleness-watching pass acts on?"
  - "ChildDriving on the RunView: trace every path a view reaches the loop, including the listing record that DobbyViewReader may read instead of the run files, and the other consumers of RunView or pass planning (planLiftPass, owned-elsewhere runs, a run at Run-Shed with a status read that failed), and settle whether each gives the intended value."
  - "d.busy in drivePasses and its comments in internal/dobbyengine/loop.go and passes.go: does a driving child keep the probe-interval wake, notices and stall watch as before, including for runs that are otherwise not drivable, and do the tests exercise that claim as well as planPass?"
  - "Scope against the Goal in _lym/discussion/decision-record.md: the Goal asks that a pass over an unchanged run cost no process and that the result be measured as lym process starts and CPU seconds per hour with ten runs in flight. Which unchanged run states still get probe-tick passes, and what do the commit messages claim or leave out about the measurement?"
  - "Other text that says the dobby re-checks or passes a running run on each probe (package docs, contracts and reference docs, stencils, operator-facing strings beyond the one changed in innerrun.go): does any of it now disagree with the new behaviour?"
---

Seed focus only; no round has been judged. The decision record carries a Goal and empty Scope, Decisions, Constraints and Acceptance sections, so the Goal is the answer key.
