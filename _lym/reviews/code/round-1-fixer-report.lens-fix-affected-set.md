```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each finding's set search against the change.

Findings left unchecked: none (F1, F2).

**LOW**: `internal/shedengine/doc.go:19-20` (package doc, unchanged by this fix) still states the old, broader rule.
- It says "A Stuck routed by OnStuck keeps its producer's reason on its history entry, and a budget halt at the row it routed to names that producer and reason as its cause."
- After the F1 fix, `routedInCause` names it only when that Stuck brought the run into the halting visit. After a goto, Done, reroute or skip arrival, the halt names no cause.
- The fix updated the twins in `run.go` (`ReasonBounceBudgetExhausted`, `routedInCause`), the status spec and `summary.md`, but not this one.

The rest of both sets is covered:
- **F1:** the non-test history writers in `shedengine` are `run.go`, `reroute.go` (three), `entry.go` and `goto.go` (two). The `stayed` predicate in `routedInCause` classifies each correctly.
- **F2:** I found no other contract text describing the budget-halt `error` or a routed Stuck's `reason`. The `Reason` field comment in `status.go:126-128` still agrees.

No throwaway repositories created.

Tool calls:
1. grep for history and `current_producer` writers: my context lacked a repo-wide writer list.
2. grep for budget-halt and `routed_to` text: my context lacked the other sites that describe them.
3. grep of `internal/shedengine/doc.go` around the budget text: the file was not in my context.
4. read of `internal/shedengine/status.go:120-131`: the `Reason` field comment was not in my context.
