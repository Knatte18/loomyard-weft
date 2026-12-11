```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I traced each function and branch the fix added or changed, with concrete inputs, and checked the callers of every changed signature and the tests the fix added.

**LOW: a raddle filing whose store write fails loses the steps warning.**
- Changed text: `internal/boardengine/raddlefile.go`, `FileRaddle`. It now ends with `if err != nil { return "", err }` and then `return stepsWarning, nil`. The closure in `internal/loomcli/raddlewiring.go` notifies the parent only when `FileRaddle` succeeds.
- What goes wrong: input is a filing whose `afterSave` (`writeRaddleStore`) fails after `board.json` was saved.
  - `FileRaddle` returns `"", err`, so the warning is dropped and nobody is notified.
  - The row's retry then reaches `raddleFilingHeld(...)` and returns `filed = slugs; return nil, nil` before `loaded`/`addedStepsWarnings` run, so `stepsWarning` stays `""`.
  - The parent is never told about the filed task's steps.
- The same happens when `boardCriticalSection` returns a `*DecisionRecordError` with the write saved.
- This leaves F1's raddle part unresolved in that failure path only. The normal path works, and `TestFileRaddle/APartWhoseBodyNamesARefusedStepWarns` covers it.

Other checks, all of which hold:
- **`addedStepsWarnings`:**
  - A note promoted to a task: prior kind note gives `""`, so it warns.
  - A task moved from hardener to darn: prior is exempt, so it warns.
  - A title-only edit of a task that already warned: same body and prior warned, so it stays silent.
  - An entry left unchanged (a batch sibling, a raddle repoint dependent, the run's own entry): prior and after give the same result, so it stays silent.
- **`MergeTasks` with `set_status` reopening a done task:** prior `isDone` gives `""`, so it warns.
- **`PromoteTo` with nothing to change (`noWrite`):** before and after are equal, so the report is empty.
- **`FileFrontTask`:** it now calls `writeReporting` and still discards the report.
- **Patterns:** each wording in the test rows maps to exactly the step it pins:
  - "the ts hub" hits the tasks step.
  - "hub's" and `lym config set` with "hub" hit the config step.
  - "Set up a hub called" hits the clone step.
  - `allSteps` still hits all three steps through "task" and "sandbox hub".
- **Callers of the changed signatures** (`UpsertTasksBatch`, `MergeTasks`, `UpsertTaskWithRecord`, `FileRaddle`, `applyWrite`, `promote`, `outputSuccessWithCount`, `outputSuccessWithTask`): the parent's greps found no callers outside the vetted packages. `go vet` and the gate pass on those packages.
- **`joinWarnings`:** it calls `slices.DeleteFunc` on its own variadic slice, so callers are not affected.
- **New test rows:** the parent's red-check showed that the default-recipe, recipe-moved-off, named-hub and raddle rows fail with their defect in place. The F3 text rows assert a literal string, so they fail on any change to the wording.

No throwaway repositories created. No further tool calls made.
