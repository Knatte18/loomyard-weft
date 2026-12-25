---
round: 2
focus:
  - "docs/research/csharp-run-trial.md, the `## Cost per row` table and the text around it: does every run have its cost per row where the records hold it (including the files `dotnet/_lym/usage/session-*.json` at each run's archive tag in the `cs` records repository), and do the figures, totals, stated source and the range quoted at the end of the Go section agree with those records and with each other?"
  - "docs/research/csharp-run-trial.md, the comparison with Go runs: do the statements about which Go runs are on record, and each row's recipe, profile, changed line count and times, match `lym report timing` on the LoomYard hub, the runs' archive tags and the landed commits, and does any conclusion drawn from the comparison still follow from the rows shown?"
  - "docs/research/csharp-run-trial.md, the fault that concerns the dropped MSBuild error line: do the cited places decide the fault? Check them against `internal/gatecli/counters.go`, `internal/gatecli/failurereport.go` and `internal/gatecli/tiers.go`."
  - "docs/research/csharp-run-trial.md, statements on gate calls, landing times and fault headings: do the labels for carried or run tiers match `lym gate report` on `cs`, do the landing times agree with the landing-gate table, and does each fault heading claim no more than its section shows?"
---

The entries name the parts of the report that need a fresh reading once they are edited.
