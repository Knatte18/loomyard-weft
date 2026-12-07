```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set.

**LOW** — `internal/shedengine/doc.go:19-20`, the twin of the rewritten `routedInCause` and `ReasonBounceBudgetExhausted` comments, was left as it was.
- It still says "a budget halt at the row it routed to names that producer and reason as its cause", with no condition.
- After the fix this holds only while that Stuck is what brought the run into the halting visit. A goto, Done, reroute or skip in between names no cause, as the `GotoAfterTheStuck` row pins.
- The package doc should say the halt names it only in the visit that Stuck began.

The rest agrees: the `routedInCause` and constant comments, the `HistoryEntry.Reason` comment in `status.go`, both additions to `loom-status-spec.md` and the `_lym/landing/summary.md` bullets.

Tool calls:
- grep for budget-halt and routed-cause wording across `internal`, `contracts`, `docs` and `cmd`: my context held no repository-wide search for twins.
- grep of `status.go` and `doc.go`: my context held neither file's text.

No throwaway repositories created.
