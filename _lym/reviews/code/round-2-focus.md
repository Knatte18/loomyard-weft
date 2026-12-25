---
round: 2
focus:
  - "`errorWord` in internal/gatecli/failurereport.go picks the log line shown for a tier run that fails before any test runs, and the task asks for that line whatever the language. Which error lines of the supported test runners does it match and miss, including exception names ending in `Error` before a colon, does it match any line that reports no error such as `1 Error(s)`, and do its comment and the rows of `TestTierFailedRun` in internal/gatecli/failurereport_test.go agree with what it does?"
  - "The preamble `outcome` in docs/research/csharp-run-trial.md is defined at docs/research/README.md as what was done because of the study, each item with its landing commit or slug. Does every item meet that, and does each named slug or commit belong to the item it is attached to?"
  - "docs/dotnet-hub.md describes a call naming several test projects, and `runInvocations` returns at the first non-zero exit. Does the guide's text agree with what the code does with the projects after a failing one?"
  - "The lines a report lists under `its output:` are described in comments on `failedRun.unparsed`, `renderFailureReport` and `reportLines` in internal/gatecli/failurereport.go and on `ReportOutputLine` in internal/gateslot/runlog.go. Do these comments agree with each other and with the lines the code puts there?"
---
