```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's change set agrees with the sibling cards, rows and cross-references it touches.

1. **MEDIUM**: card 12's new once-a-second wait has no wake-up entry, unlike its siblings.
   - Changed text: card 12 Intent, "Otherwise it waits for that listener's drain … reading the listener's lock once a second, prints that wait, and then starts the new listener".
   - Cards 7 and 9 each add a once-a-second wait in this plan. Each one also adds a bullet to `PATTERN-daemon-wakeups.md` and an `unboundedWaitFiles` entry. Card 7 does it for the free-space sampler, and card 9 for "The drain loop's file joins `unboundedWaitFiles` and gains a bullet".
   - Card 12's new polling wait in `startFarmListener` does neither, and card 12's Edit list does not name `pattern/PATTERN-daemon-wakeups.md`. That PATTERN file's list of loops (lines 120-132 in context) names each timed wait. This one would be missing.

2. **LOW**: card 1 still describes `RunBufferBytes` as the listener's buffer only.
   - Changed text: card 7, "a buffer holding more than `farmwire.RunBufferBytes` ends that run with no verdict, as the listener's relay does on card 8".
   - Card 1 line 52 still says "`RunBufferBytes` is the 8 MiB a listener buffers per run (D3)". The constant now also bounds the farm side's per-run buffer, so card 1's definition is stale.

3. **LOW**: card 8's doc rewrite describes the socket and drain, which only card 9 builds.
   - Changed text: card 8, "The listen paragraph of `internal/gatecli/doc.go` is rewritten to match: the listener holds one farm at a time, refusing a second, relays runs over the listener's unix socket, and drains before it exits."
   - Card 9 creates the unix socket (`Paths.Socket`, `serveSocket`) and the drain (`drainWhen`). Card 8's ImpactSummary says "the relay is new and has no gate caller until card 9".
   - So once card 8 lands alone, the doc it writes claims a socket and a drain that do not exist yet. The socket and drain clauses belong on card 9, which lists `internal/farmlisten/doc.go` under Extends and does not edit `internal/gatecli/doc.go`.

4. **LOW**: card 6 lists symbols it now reads nowhere in its Uses.
   - Changed text: card 6 Intent, which names `lymdirs.FarmGoCacheDirName`, `lymdirs.FarmGoModCacheDirName`, `gaterun.EnclosingGateEnv` and `gateslot.InheritEnv` as env entries the runner replaces.
   - Card 6's Uses still lists only `RunAttempt`, `StampFlags` and `BuildFarm`. The sibling cards list each cross-package symbol they read; card 7, for example, now lists `internal/proc#PIDsWithEnv`. Card 6's dependency on card 5's two new constants is not recorded.

No further tool calls were made; the context held every changed card and the review.
