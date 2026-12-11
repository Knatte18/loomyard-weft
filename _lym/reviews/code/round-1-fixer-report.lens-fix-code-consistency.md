```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set through the consistency lens, covering F7 (graceEnv literals), F2 (helper callers) and F6.

No findings.

Checked sets:
- **F7:** a second inline `graceEnv("1m")` remains at `internal/gatecli/detachfront_integration_test.go:726`. The review named only line 633, and the same grace sits in the same file beside `holdEnv`. This is not a finding. That line sets a grace for a different run, and the review did not ask for it to change.
- **F7:** `abandonGrace` is defined once, at line 78, and used once, at line 636. No other file in `internal/gatecli` refers to it or to `leaseCap`.
- **F2:** `stepUntilUnanswered` has two callers, both in `module_test.go` (lines 402 and 411). The reason assertion was added only after the sweep step. The chase step at line 402 is settled by the chaser, so it needs no holder-gone check.
- **F6:** `started` has no remaining references in `area_test.go`. `booted` replaces it.

Left unchecked: the F8 summary wording against `keepsInArea`, and the F5 trailer commit's text against the commit bodies. Neither is a set search.

Throwaway repositories created: none.

Tool calls:
1. One `grep` over `graceEnv("`, `abandonGrace`, `leaseCap`, `stepUntilUnanswered` and `AdvanceByWaitsWhere`. Rerunning the F7 and F2 set searches needed code outside my context.
