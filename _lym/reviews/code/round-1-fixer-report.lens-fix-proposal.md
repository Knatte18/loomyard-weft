```yaml
lens: fix-proposal
outcome: reported
```

Lens `fix-proposal`: I challenged the review's proposals for F1–F9 as the fix carried them out.

- **MEDIUM**, `internal/shedadapters/bouncerdecision.go`, the `routeDecisions` docstring: F1's proposal updated `OperatorSettles`, `doc.go` and the spec, but not this docstring, which now states behaviour the code no longer has.
  - It says "A round with no decision yet escalates with cause decision after writing the snapshot of the decision record", with only the `BlockingEscalates` budget case as an exception, and "A pending continue or accept is settled."
  - With `OperatorSettles` set, `holdBeforeOperator` can instead return Stuck from `rejudge` or for the next round, writing no snapshot and no escalation.
  - A pending accept also goes straight to `acceptRound`.

I found no case where the carried-out proposals give wrong behaviour:
- **F1:** a held round writes no escalation record, but the next round still holds the decision finding, because `routed` comes from the fix round's snapshot record (`roundcontext.go:164-167`, `burlerfix.go:377-378`), not from the escalation. The holds are bounded by the budget or the hard cap.
- **F2–F9:** I built no breaking case.

Throwaway repositories: none created.

Tool calls:
- One `grep` for how `routed` is set, in `roundcontext.go` and `burlerfix.go`: my context showed `held := routed && …` but not where `routed` comes from.
