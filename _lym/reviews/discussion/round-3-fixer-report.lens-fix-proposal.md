```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F21's D6 rewrite, F22's D9 rewrite) by building cases where they go wrong.

Proposals challenged:
- F21 (1): store the last full tick's time as the full-left time.
- F21 (2): run the gap rule on every tick that records.
- F21 (3): name the gap bound as one constant, about twice `idleCeiling`.
- F21: the acceptance row for a restart below `full`.
- F22 (1): `Bolt.Push` and `Bolt.PushRecorded` return losses together with the push's error, accumulated over retries.
- F22 (2): `pullBoltForCatchUp` becomes a fourth appender.

Findings:

1. **MEDIUM.** D6, the new gap-rule paragraph ("Every tick that records, at every level, runs the gap rule before it records … A tick that itself runs past the bound holds the notes filed meanwhile, which leaves them to the operator.").
   - Summary: with the bound now a fixed two minutes at defaults, and checked on every tick, one slow tick under `full` permanently holds the notes a running intake agent filed meanwhile. That silently drops them from the automatic intake-to-triage path the goal is about.
   - Case: the prime sits at `full` and an intake agent runs in its own window, filing bug notes. One dobby tick takes over two minutes, which a probe Bolt fetch, a catch-up retry or a push backoff can do. The tick's time is taken at its start (`loop.go:673`, `d.lastTick = now` at :696). So the next tick sees a gap over the bound, and every unseen bug note created since then goes into the held set. Held notes are never listed and never come due.
   - Why it is wrong: the dobby ran throughout and the prime never left `full`, so nothing was filed during an absence. The fixer's own sentence states this outcome but does not bound it.
   - Evidence: the gap bound is twice the longer of `idleCeiling` (one minute, `loop.go:29`) and the probe interval (default 30 s, `beamcli/dobbydeps.go:79`). The wait is `max(nextWait, probe, wakeFloor)` (`loop.go:722-726`), so the gap between recorded ticks also includes the tick's own run time, which nothing bounds.
   - Alternative that holds: key the gap rule to the absences the loop already detects, not to elapsed time. Those are a fresh start, where `recordStart` owes the catch-up (`loop.go:588`), and a sleep the sleep watch saw (`loop.go:787-795`). Alternatively, measure the gap from the end of the last recorded tick.

2. **LOW.** D9's replay-loss bullet ("in the dobby's Bolt pulls … and the catch-up's `pullBoltForCatchUp` in `internal/battencli/catchup.go`").
   - Summary: the named appender is not the dobby's alone. The bullet's lead and the actor are left unstated for its other callers.
   - Evidence: `HubCatchUp` is also wired by `lym adopt` (`internal/adoptcli/deps.go:103`) and by a batten pass's own catch-up (`internal/battencli/wire.go:1069`), as well as the dobby (`internal/beamcli/dobbydeps.go:462`).
   - Effect: those losses also get events, which is harmless or even wanted. But "in the dobby's Bolt pulls" understates the scope, and the actor for an adopt or pass caller is left to D8's general rule.

No case found against F21 (1). With a dobby restarted below `full`, the full-left rule and the gap rule both hold the outage notes, which matches the new acceptance row. No case found against F22 (1) either: a change lost in one replay is gone from the local commits, so a later retry cannot report it twice.

Tool calls: one grep for `HubCatchUp(` callers, to learn whether `pullBoltForCatchUp` runs outside the dobby. My context held only the function's definition. No throwaway repositories were created.
