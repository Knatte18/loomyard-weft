---
round: 1
focus:
  - "internal/gatecli/counters.go (vstestCounter.Unparsed, startInvocation, handle) with its callers: across several invocations in either order (a failing project first, last or in the middle; several failing), does the report show why each failed project failed? Check when the report reads Unparsed, and when the results file updates the discovered count that Unparsed compares."
  - "internal/gatecli/failurereport.go (tierFailedRun): the silent-run condition now covers local runs of every language and every kind of run that reaches it (tier, vet, guard). Which of these can newly show a line, is that line a cause of the failure, and does a failure before any test ran show its error line when the discovered count or the failures or unparsed lines are non-empty from another invocation?"
  - "internal/gatecli/tiers.go (scopeInvocations): with one explicit target per invocation, how do exit codes, timeouts, counts, results files, logs, -C, class filter terms, nested-module targets and farm runs combine across the invocations? Does the call report them as one result, and does a later project still run after an earlier one fails, as computed scopes do?"
  - "internal/gatecli: other paths that build a `dotnet test` command from several explicit targets and do not go through the changed chunking (card-verify, --card, farm, a tier whose command or all_targets differs). Does each run one project per invocation?"
  - "Prose against code: docs/dotnet-hub.md, internal/gatecli/doc.go, the Unparsed and unparsed comments, and docs/research/csharp-run-trial.md with docs/research/README.md. Does each claim hold in every case it states, including a failing project among passing ones?"
  - "Tests (counters_test.go, tiers_test.go, failurereport_test.go): do they exercise the changed paths, such as a run of several invocations reaching the failure report, and do renamed or changed expectations still check what their case names say?"
---

Seed focus from the decision record's three asks and the diff of commit 5e85e7a17.
