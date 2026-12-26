```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked whether the F1 and F2 changes agree with their sibling code, tests and docs.

Finding sets left unchecked: none.

no findings

Tool calls:
- Searched `internal`, `contracts`, `docs`, `cmd` and `tools` for branch-name messages and branch-switch wording (F1), because the earlier search covered only `shedarbiter` and `sheddriver`.
- Searched `internal` for `ancestorArgs`, `logArgs`, `spawnDetached` and `headPlace` (F2 and the new function), because I needed every remaining use after the edit, including any clash with the new name.
