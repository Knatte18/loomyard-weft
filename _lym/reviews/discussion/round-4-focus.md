---
round: 4
focus:
  - "In the decision record's D6 (the held set for bug notes under a beam at `full`), settle whether a bug note filed after the dobby's last tick that read the prime at `full` and before the tick that first reads it below `full` is held, whether the gap rule runs on every tick that records and not on a triage tick only, so a dobby restarted below `full` holds what was filed while it was down, and whether the gap bound is one named quantity. `dobbyengine`'s wait between ticks (`nextWait` in internal/dobbyengine/loop.go) is the probe interval while a run is in flight and doubles to `idleCeiling` while idle, so 'two tick intervals' needs a fixed meaning."
  - "In the decision record's D9 replay-loss bullet, settle whether every local board write that a replay can drop has a named appender for its loss event: `syncBoard`, `pushOwnerCommit` and `pullBolt` named, and the push whose replay applied and whose push then failed (`retryBoltPush` replays once per rejection in internal/fabricengine/pushclassified.go, and `replayBoltOntoUpstream` passes its `ReplayOutcome` only to `logReplay`), and the dobby's catch-up pull `pullBoltForCatchUp` in internal/battencli/catchup.go, which calls `Bolt.Pull` and drops the outcome. Settle too that the bullet's 'once the pull or push has returned' covers a push that returns an error."
---

Round 4 targets the two holes still open after round 3.
D5 and D8 closed and need no re-check beyond a read of the record as a whole.
