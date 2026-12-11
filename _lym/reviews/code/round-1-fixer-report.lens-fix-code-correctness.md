```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set (fix-code-correctness).

**MEDIUM: `report()` setting `prebuiltLost` from `FindPrebuiltLostNotice(string(result.log))` (`internal/gatecli/run.go`)**

A budget re-run that loses its binary makes a real first-run failure read as unjudged.

Concrete case:
1. The tier run fails a real test, and a touched package is over its time budget. `checkBudget` does not skip failed results (`internal/gatecli/budget.go:232-241`).
2. The budget re-run loses its prebuilt binary, so `runInvocations` writes the notice into `again.log`.
3. `budgetRerun` appends that log to the first run's log (`budget.go:300`).
4. `report()` finds the notice and `ExitCode != 0`, so `prebuiltLost` is true.
5. `unjudgedRuns.add` puts the run in `lost`. With no other judged failure the call closes with `PrebuiltLostLine`, the detached cold fixer is skipped, the landing reads the call as unjudged, and `--stop-on-fail` does not stop.

This is the defect F1 set out to remove, one level down: a notice that speaks for one run (here the re-run) is read as covering the whole run. A fix would read the notice before `checkBudget` appends the re-run's log, or carry it as a `tierResult` field set by the attempt whose verdict stands. `runSkippedHere` also appends `again.log`, but only to a passing farm result, so it is unaffected.

No other findings. The new tests' red checks are in the transcript, and `prebuilt.lock` does not collide with the slot pool's `slot-*` file patterns.

Tool calls:
1. Grep of `FixerHead` and `endSpent`: my context lacked the readers of the field; an equal baseline and head is already skipped.
2. Grep of `budget.go` log appends, `PrebuiltDir` and the pool's directory scans: none of these were in context.
3. Read of `budget.go:225-324`: needed to see whether failed results reach the re-run.
4. Grep of the pool's file-name constants: needed to rule out a collision with the new store lock file.
