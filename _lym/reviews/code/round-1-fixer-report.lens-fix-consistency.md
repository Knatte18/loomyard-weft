```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Checked: every reference to the removed or renamed symbols (`processesWhere`, `ProcessesWhere`, `FarmGoDirName`) and to `prepareInstallDirs` and `prepareRAMRoot`. All callers and docs agree with the new signatures and behaviour:
- No `processesWhere` and no `FarmGoDirName` remain outside `_lym`.
- `Run`'s doc, `prepareInstallDirs`'s doc and the call before the RAM root agree with each other.
- The `lymdirs` install-directory doc still holds.

Minor, not a finding: `Options.RunnerBinary`'s doc doesn't say that `Run` now changes the binary's mode. The change set didn't make that doc wrong.

Tool calls:
1. Grepped the Go and markdown files for the changed symbols and the "root alone" phrase, to find stale twins. My context held no whole-repo view of them.
