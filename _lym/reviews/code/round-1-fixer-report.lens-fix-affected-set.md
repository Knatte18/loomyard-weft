```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun the set searches for the findings whose premise is a set, and check the fix covers every member.

- **F1:** The only `/proc/[0-9]*/cmdline` scan left is `farmkit.ProcessesWhere`, at `farmkit.go:204`. No `processesWhere` or `farmserve.ProcessesWhere` reference remains.
- **F3:** Every `ProcessesNaming` call site (three, across the gatecli and farmlisten tests) now execs `tail -f` on the pid file. No `sleep` remains within four lines before any call.
- **F5 and F10:** `prepareInstallDirs` has two callers: `serve.go:124` and `rootprep_linux_test.go:83`. Both use the new two-argument signature.
- **F15:** `FarmGoDirName` has no remaining reference anywhere in the repository.
- **Left unchecked:** F2, F7, F8, F11 and F13. Their premises are single sites, not sets.

Calls made:
1. One Bash call with a grep for each of F1, F3, F5 and F15. I ran them to rerun the findings' own searches, since my context held only the pre-change states.
