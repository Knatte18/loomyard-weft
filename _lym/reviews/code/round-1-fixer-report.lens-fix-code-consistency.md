```yaml
lens: fix-code-consistency
outcome: reported
```

Checking the fix change set for agreement with its surroundings and for coverage of the sets it had to reach.

**Sets left unchecked:**
- **F1:** I checked the commands with internal audience and the daemon or wait-style `Use:` names. I did not sweep blocking role or operator verbs such as `webster await-batch` or the shuttle, burler and webster run waits.
- **F3, F4, F5:** none.

**Findings:**

1. **MEDIUM: `WaitingProcessAnnotation` set and the summary's "in the waiting commands: …" list.**
   - Some long-lived processes that mostly wait carry no annotation: `creel daemon` (`internal/creelcli/cli.go:932`), `orch watch` (`internal/orchcli/watch.go:262`), `reed watchdog` (`internal/reedcli/watchdog.go:833`), `view serve` (`internal/viewcli/cli.go:94`) and `peer serve` (`internal/peercli/cli.go:476`). `reed follow` (`internal/reedcli/follow.go:34`) looks like one too, judging by its name only.
   - F1 and the Goal ask for the bound on "lym's waiting processes". The fix covers only the kinds the review named, plus `run`, `pusher` and `farm listen`.
   - The summary presents its list as "the waiting commands", and its `## Not covered` section does not say these are left out.
   - Either annotate them or name the gap in the summary and in the F1 deferred reason.

2. **LOW: `_lym/landing/summary.md`, title.**
   - The title still reads "Bound gitrepo's object cache and release it when a store sits idle".
   - The change now also lowers the collector's target in many commands, and the blast radius became `cli`.

**Checked and consistent:**
- The `--until-stop` keeper is a `step --loop-keeper` process (`internal/shedverbs/loopwait.go:153`), so the `step` annotation reaches it.
- No non-test code reads objects through the store except via `checkoutStorage`. `syncPacks` probes only the zero hash, so the `lookedUp` condition misses no read that fills the cache.
- The comments in `gogit.go` and `doc.go` match the new release rule.

No throwaway repositories created.

**Tool calls:**
1. Grep for internal-audience and long-lived `Use:` commands: my context showed only the annotated files.
2. Grep for object-store access outside `checkoutStorage`: my context did not cover the other `gitrepo` files.
3. Grep for how the loop keeper is launched: my context lacked the launch site.
