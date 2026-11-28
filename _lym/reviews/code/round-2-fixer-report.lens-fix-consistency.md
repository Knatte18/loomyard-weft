```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F28, F29 and F30 change set.

no findings

Outside the lens's findings: `TestContract_TheRealKWinAppliesAsRecorded` still compares only line kinds, not field names. F28 named only the read-only test and the fix did not make the apply test worse, so the rubric excludes it.

Tool calls:
- One `grep` for references to `stateErr`, the contract test and its comparisons, and for hand-written errors or `os.Getwd` in sibling test files: my context did not show repository-wide references or those sibling files.
