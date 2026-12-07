```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F5 and F1 text changes.

no findings

Tool calls:
- A repository-wide grep for the old figures, commit and "second farm run": my context did not show whether other copies existed. The output was mostly unrelated matches.
- The same grep narrowed to the study, its index, the change description and `internal/gatecli`: needed to read those matches. No old figure or commit remains. The "second run" wording left in the change description records earlier calls and agrees with the added sentence.

No throwaway repositories created.
