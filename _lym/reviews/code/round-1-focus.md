---
round: 1
focus:
  - "internal/beamcli/dobbyrunwatch.go arbiterHoldsChildStop against battenshed's eligibleStopHold: do both give StopHold the same facts (episode start, park marker, off-seen time, arbiterstop.HoldReading inputs, child states filtered), including a child status file rewritten during one stop and a park marker left over from an earlier stop?"
  - "internal/dobbyengine/runwatch.go watchRun returning the unread state for a held stop: which changes readWatchedRun made to the watch are discarded, and what does that do over later ticks (episode counting, once-per-episode warnings, rows level, a second stop after a resume, a landing, a dobby restart)?"
  - "Run watch level rows and stops other than a halted child (WaitDied, unread child, batten's own state, a failed child): which of them can still carry a line about a stop the arbiter holds, or be withheld although no arbiter will act on it?"
  - "The decision record names both the run watch and the autonomy module, and asks that the orch hear of a handed-on or expired stop with the arbiter's question: trace every path that mails the orch about a stop (autonomy items, dobby notices, batten's notice, the driver's hand-back) and check each against that, including what the run watch line carries after a hand-on."
  - "internal/sheddriver: after the settle post is removed, does any doc, spec, stencil or comment still say the parent hears an outcome line, and is any seam, test field (wantNoNotice, orchRecorded) or removed test assertion left unused or uncovered?"
  - "internal/beamcli wiring of ArbiterHolds: the engine tests fake the seam, so is the real reader, with its path resolution and error returns for a run without a task worktree, covered or correct by reading?"
  - "_lym/landing/summary.md: check its claims against the diff, including the autonomy-module claim, the no-extra-reads claim and the Merge danger door and blast radius."
---
Seed focus from the decision record, the commit messages and the diff of the review range.
