```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 fix covers every site that emits or pins a native CLAUDE.md in the Codex manifest.

No findings.

The one `DeliveryNative` emitter in codexengine is `claudeFileCandidate` at `internal/shuttleengine/codexengine/manifest.go:348`, which the changed `claudeFileCandidates` now handles. The other hits are the constant's definition and a generic `shuttleengine` manifest test whose own fixture is unaffected. No other test in the repository pins `DeliveryNative` for a Codex `CLAUDE.md`.

The fix leaves nested directories above the working directory as they were. The omission applies only to `dir == launched.workDir`, which matches `claudeFileIsUnread` (`instructionfiles.go:119`). That function skips the pointer only for the working directory's own file.

I did not check the `shuttleparity` tests on their own. The gate run that passed covered `./internal/shuttleparity` and reported 0 failures.

Calls (1):
1. `grep -rn "DeliveryNative"` over `internal` to list every site that emits or asserts `native`. My context held no such search.
