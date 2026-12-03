```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F1 fix changed (`afterNotice` in `gatedRunWithNotice`, `internal/shuttleengine/run_test.go`).

no findings

I traced these paths:
- **No notice (baseline):** both channels are pre-closed, so both selects return at once.
- **Notice never started:** the `default` branch runs and the step ends the turn, as before.
- **Passing notice run:** `noticeSent` closes and the timer is never reached.
- **Re-prompt sleeps while holding `sendMu`:** the timer fires, `t.Errorf` runs, the step appends `STOP:turn2` and Wait goes on. The parent's red check showed this failure at 30s.
- **Notice `Send` sleeps while the step is blocked, or is itself the first sleeper:** the timer releases `once.Do`, so the test fails instead of deadlocking.
- **Second `afterNotice` after `Wait`:** its only caller is the same test goroutine. A second timeout could leave the notice goroutine running, but only in a run that has already failed.

The helper's signature and its callers are unchanged. In the parent's other red check, with the `sendWithin` lock removed, the subtest failed in only some of the 20 runs. Detection there depends on scheduling, which the review already notes and the fix did not change. `git status` was clean after both breaks were restored.

Further tool calls: none.
