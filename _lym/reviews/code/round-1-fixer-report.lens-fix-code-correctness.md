```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed, which is the new test row in `scopes_integration_test.go`.

No findings.

- The new row sits after the `writeCardKeys(true)` batch call. It edits `lib/lib.go` to `return 4`, then runs `--gate card --card 1` and expects `["./lib"]`, `["."]`, then the tier0 guard group, then the tier1 guard group.
- With `runTiers` in place the row passed. The earlier run of `TestGateTest_Scopes` under tier1 showed 75 passed and 0 failed.
- With `scope.go:283` changed to `keptTiers` alone, the row failed. The failure was at `scopes_integration_test.go:688`: got `[["./lib"] ["."] ["./consumer" "-run" "^(TestConsumerGuard)$"]]`, where the tier0 guard group was missing. So the row fails when the covered-tier half is removed.
- `scope.go` was restored to `runTiers(cfg, keptTiers(cfg, request))`, and `git status` showed only the three intended files modified.
- No signature or behaviour changed in non-test code, so no caller is affected.
- Only the integration test and two docs changed (the stencil and the pattern file), and neither affects runtime code.

Further tool calls: none.
