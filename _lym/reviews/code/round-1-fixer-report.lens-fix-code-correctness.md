```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the code the fix changed.

**BLOCKING: `join-parts` still waits a full cap per part, so F8 is unresolved for the verb it names.**
- **Changed text:** `internal/loomcli/wiring.go`, the full wiring's `PlanIndex` (`NewQueuedIndex(..., c.planSlotWait, nil)`), and the lightweight wiring's `c.sharedPlanSlotWait`.
- **Evidence:** `verbUsesLightweightWiring` (`internal/loomcli/cli.go:369`) does not list `join-parts`, so `arm.go` runs the full `c.wire` for it. Its join closure (`joinparts.go:119`) therefore uses `c.env.PlanIndex` with the fresh-per-load `c.planSlotWait`. The shared deadline never applies to it.
- **Concrete case:** with 4 parts on a full slot pool, the chair blocks up to 4 × 250 s. Before this round it was 4 × 60 s, so the F2 change made F8's case worse.
- **Stale claims:** the commit subject "one verb call's loads share the wait" and the same sentence in `_lym/landing/summary.md` are false for `join-parts`.
- **Possible repair:** have the `join-parts` closure build or swap in an index over `c.sharedPlanSlotWait`, leaving the run's gates on `c.planSlotWait`.

**LOW: the new test does not cover which wait either wiring passes.**
- **Changed text:** `TestPlanSlotWait_OnAnEngineKeepingNothingWarm` in `internal/loomcli/parkwait_test.go`.
- **Evidence:** it calls `planSlotWait` and `sharedPlanSlotWait` directly. Putting `c.callerWaitCap` back at the lightweight `NewQueuedIndex` call, which is F1's original defect, leaves it passing. The same gap is why the `join-parts` miss above went unnoticed.

I found no other correctness defect in the changes for F3, F4, F5, F9, F10, F14 or the stencils.

Tool calls:
1. `sed` and `grep` over `internal/loomcli/arm.go` and `cli.go`, to see which verbs take the lightweight wiring; my context did not show this.
2. `sed` of `verbUsesLightweightWiring` in `cli.go`, to read its verb list, which the first call did not print.
