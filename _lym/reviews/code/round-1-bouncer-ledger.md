---
round: 1
ledger:
    - key: study-preamble-outcome-lacks-slug
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: error-line-fallback-misses-exception-names
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: guide-omits-stop-at-first-failing-project
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-keep-no-test-event-wording
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 filed four findings, all open.

- The study's rewritten `outcome` in `docs/research/csharp-run-trial.md` names no commit or slug for its items (F1).
- The `errorWord` fallback in `internal/gatecli/failurereport.go` misses names such as `ModuleNotFoundError:` (F2).
  The reviewer checked the pattern against sample lines and drove no real pytest run.
- `docs/dotnet-hub.md` does not say that the run stops at the first failing project (F3).
- The comments of `reportLines` and `ReportOutputLine` keep the older "no test event carried" wording (F4).

The review found the .NET change itself does what the task asks.
It set aside, as outside the diff's scope, a whole run over an `all_targets` of several projects.
