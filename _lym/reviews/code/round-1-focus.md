---
round: 1
focus:
  - "internal/dobbyengine/runnotice.go, noticeCondition and judgeAgents: which paths return before an activity stamp with atWork is built, or without reading the agents or the wait? For each, does the run-at-work finding the row-overrun stall reads match whether a gate process or a mid-turn agent exists?"
  - "internal/dobbyengine/runstall.go, readRunningStalls: when are atWorkRuns and unreadQuiet filled relative to the stall read (probe and non-probe ticks, skipped runs, failed reads)? Can an overrun stall open or be dropped on a tick with no current finding?"
  - "internal/dobbyengine/runstall.go: what happens to an already recorded overrun stall, and its pending or sent chase, when the run is found at work on a later tick? Does that fit the doc comments, the package doc and the board entry's first idea?"
  - "SessionState busy and waitLive as signs of work: can either stay set for an agent or process that is dead or hung, so a stuck run is never chased by this or any other stall or notice?"
  - "internal/dobbyengine/runstall_test.go, WorkUnderWayHoldsItOffUntilTheWorkEnds: does each case fail without the change it names, and does the unreadable-read case exercise keeping an already recorded stall, which the doc states?"
  - "_lym/landing/summary.md: check its claims against the diff, including the list of what counts as a live wait, the extra-read claim, and the Merge danger door and blast radius."
---
