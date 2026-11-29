```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness: checked the fix's changed functions, their callers and the added tests for wrong results, broken callers and tests that pass with the defect in place.

no findings

- `classOf`, `haltEntryIndex`, `ensureTracked`, `loadStops`/`openFoundStop`, `recordHalt`/`handBack` and the `handOver` failure paths hold on the inputs traced.
- The `RowStopNotice`/`HandBackNotice` signature change has no caller left unupdated, and no other test pins the old marker or halt-key format.
- The added regression rows for F1, F2, F3, F5, F9, F12 and F13 would fail with their defect in place. The F6, F7 and F8 rows are coverage additions.
- Residual outside the fix's reach, not a finding: when `facts()` fails in-process right after a fresh step at an awaiting stop, no record is open to take a class from, so that hand-back still carries no stamp.

Tool calls (1 of 6):
- Grep over `*_test.go` for the hand-back marker, halt-key and `opened` strings: my context did not show whether other tests, integration-tagged ones included, pin the old formats.
