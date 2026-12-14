---
round: 3
focus:
  - "Card 7 `serve` paragraph (_lym/plan/07-viewcli-verbs.md) and card 5's re-exec: PATTERN-child-processes and decision D1 require a self re-exec'd process to call proc.ReapInheritedChildren before it starts a child, and PrimeOfHub can start git through fabricengine.PrimeName (internal/fabricengine/worktreelist.go:25-29). Does the plan make the call early enough, with a matching Uses entry and a stated behaviour on failure?"
  - "Card 7 `TestViewServe_HoldsOneServerAndEndsIdle`: can the test hang or fail on a loaded machine, given serve's idle bound, its production LockWait for the second serve, and the time `lym view open` takes? Is every wait in it bounded, and is LockWait stated in the plan?"
  - "Cards 5 and 7, server.log and the pid: card 7 says the log's first line holds the server's pid. Check whether card 5 and card 7 together make that true when server.log is appended to across runs and the pid is logged only after the bind, so that a refusal never names the pid of a dead process."
  - "Cards 3 and 4, layout validation: check what a route does with a later layout that repeats a path segment, a layout with an empty name (tab URL /h/<shortname>/l/), and `layouts: []` when /h/<shortname> redirects to the first layout."
---

The first two entries cover the two BLOCKING points of this round's `serve` work. The last two are open questions about behaviour that has not been settled either way.
