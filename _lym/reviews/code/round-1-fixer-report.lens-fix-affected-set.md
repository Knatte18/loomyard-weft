```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix's change set.

**Left unchecked:** no set-premise finding. F7–F11, F13 and F14 are single-site, so I ran no search for them. F5 and F6 are `decision` findings.

Searches for F1/F2 (every Code-Review budget reader): no further reader of a task run's budget turned up. `wiring.go`'s readers all sit after the overlay, and `beamcli/deps.go` `CodeReviewCaps` reads the prime's config. `loomReviewBudget` in `arm.go` skips the overlay, but `loadRouting` overwrites `routing.MaxBounces` with `shedPaths.MaxBounces`, so I raise nothing for it.

**Findings**

1. **MEDIUM**: `codeBudgetZero` (`internal/loomcli/landingdeps.go`) and the Risk budget paragraph in `internal/loomcli/doc.go`. Under `lym loom run`, the off check and the engine can read different budgets.
   - `wire` fixes `Segments` and `MaxBounces` once, at process start. `codeBudgetZero` now ranks the change again at each call, including commits made since that start.
   - Case: `lym loom run` wires over a Markdown-only change with `low_profile: speed`, so the engine's Code-Review is off. A later commit in the same process touches `high_paths`.
   - At Parent-Align the check then reads "on", and `judgeFixerChange` returns early at `if !reviewOff` (`internal/landingshed/parentalign.go:442`). The over-cap check is skipped, while the engine in that process still runs no review round. That is the F1 hole again.
   - The doc says both "the landing's check … read[s] that budget" and "A `lym loom run` process keeps the budget it wired at its start". Both cannot hold for that process.
   - Stepped drivers are unaffected as far as this goes, since each step wires afresh.

2. **LOW**: F12's set of untested degrade paths is only partly covered.
   - The finding names `highRiskChange` (no parent branch, unreadable diff) and `withRiskBudget` (standalone). The fix added only the standalone step and the decode row.
   - The `withRiskBudget` degrade branch that F4 added (unreadable change: Warn, `cfg` unchanged) has no test either. Changing it back to `return cfg, "", err` would fail none of the new or changed tests I can see.
   - The two `highRiskChange` degrade paths are still untested. The review's `fix` key did not ask for them.

**Tool calls** (4):
- grep of non-test Go for Code-Review budget readers: my context held only the earlier, narrower searches.
- grep of Go, Markdown and YAML for statements of the risk behaviour: my context had only per-file greps.
- grep for where `routing.MaxBounces` is set and used: needed to judge whether `loomReviewBudget` is a live reader.
- grep of the recipe packages and `parentalign.go` for settings readers and the `CodeReviewOff` consumer: `judgeFixerChange`'s code was not in my context.

I created no throwaway repository.
