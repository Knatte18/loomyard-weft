---
round: 3
focus:
  - "Dropping the farm role, server side: in lymnet/farmserve (rootkeeping.go keepRoots, peerruns.go PeerRuns, serverkeeper.go decideServerStep and serverFacts), does a server whose machine dropped its farm role while its peer service runs remove the peers' files from the disk root without waiting for the next timed clean-up, stay up until that root holds none, and then stop, as the arbiter ruled with the words \"Build it for a machine that drops its farm role while its peer service runs, and accept the gap for `lym peer leave`.\"?"
  - "Dropping the farm role, join side: in own-user mode, does `lym peer join --farm-for none` (internal/peercli/start.go keepAndStart, reached through finishJoin and readyMachine) leave the farm server running so it can empty its disk root, is the server still stopped afterwards, and are the other modes unchanged?"
  - "Dropping the farm role, text and tests: do the help text in internal/peercli/cli.go, the join text in join.go, internal/peercli/doc.go, lymnet/farmserve/doc.go, docs/gate-farm.md and the note of `lym peer leave` in block.go match the behaviour, including the step to take before leaving, and do the tests check the new keep-or-stop and prune behaviour and the disable call without a stop?"
---

Round 3 has one gating matter left: what happens to the peers' files on disk when a machine drops its farm role.
The setup scripts question is ruled on by the arbiter and needs no focus entry.
