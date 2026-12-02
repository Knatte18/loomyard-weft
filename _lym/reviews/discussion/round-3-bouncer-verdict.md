---
verdict: CONTINUE
rationale: "No BLOCKING finding, but F21 (key held-set-misses-backlog-while-full-off) and F22 (key replay-loss-event-no-writer) are design MEDIUM on keys open in earlier rounds; F17 and F20 resolved and each carry is narrower than last round, so progress rules out CIRCLING."
---

Round 3 carries two findings, both `design` at MEDIUM, and both sit on keys open since round 1.

- F21 maps to `held-set-misses-backlog-while-full-off`.
  Round 2's holes (a note filed under a beam already at `full`, a note filed while the dobby was down) are mostly closed.
  What remains is the first-tick window, the gap rule that runs on a triage tick only, and a gap bound that names no quantity.
- F22 maps to `replay-loss-event-no-writer`.
  Round 2 had no appender for the board pusher's and the dobby's replays.
  The record now names three appenders.
  What remains is a push that fails after its replay applied, and the dobby's catch-up pull.

F17 resolved: D5 writes the verdicts before it prints issue text.
F20 resolved: D8 commits each event line in the lock hold that wrote it, so `uncommitted-event-line-blocks-pulled-writes` is closed.

Both open findings are gating, so the loop does not converge.
Neither is circling: each round's holes are narrower and different from the last, the count fell from 4 to 2, and no BLOCKING finding remains.
The review has no `## Focus departures` section, so there is nothing to ratify or reject.
No finding is relabelled.
