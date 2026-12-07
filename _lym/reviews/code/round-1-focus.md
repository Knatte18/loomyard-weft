---
round: 1
focus:
  - "`carryNudge` and its call site in `knockOffRun`: can a failed or partial stall read (unread kinds, an unreadable child, a tick that skips this branch) drop `KnockOffState.Nudge` or read its stall as gone, causing a false lym-settle event or a second nudge at one row visit?"
  - "`nudgeFirst` and `carryNudge` across the stall lifecycle: check pause and lift, re-exec, the idle and overrun stalls of one visit covering each other, a changed autonomy level, and a piecer or orch send that fails and is retried. Does each stall go on exactly once, with a true outcome line and without waiting forever?"
  - "`activityStamp.agent` from `AgentRun.Producer`: is that value an address creel delivers to, is the agent with the newest activity the one holding the row (several runs, finished agents, drivers), and is `rowAgents` filled on every tick on which a chase can fall due?"
  - "`GoClient.ReplyOutcome` against the creel daemon's wait-reply verb: what does a timed-out or abandoned wait leave behind (waiter state, reply delivery or consumption, mail to the dobby's program name), how long can the probe tick block, and which errors does a stale or unknown message id give on later ticks?"
  - "The nudge as a creel question: what does creel itself then do with it (chases, unanswered records, the dobby's own open-question stalls, run notices reading the agent as active because of the nudge)? Can the nudge's own delivery end the idle stall and record a settle although the run did not move?"
  - "Scope and claims: does the diff do what the board entry asks, including the piecer's own nudge-then-read path for other stop classes? Do the change description's claims, its `two-way` door (the knock-off memory gains a field) and its blast radius hold against the diff?"
---

Seed focus for round 1, set from the decision record, which holds the board entry alone, and a first read of the range.
