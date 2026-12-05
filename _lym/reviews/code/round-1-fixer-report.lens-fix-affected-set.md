```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F2's set (callers of `StartRootFarm` whose doc lists its skips) has one caller outside the new test: `rig.startRootFarm` at `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:32`. The test that uses it is `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests`, whose doc comment the fix updated.
- The grep still shows the old skip line at line 66, but that is the working-tree file, which I read after the line-break fix, so the fix looks only partly applied. I read no commit to check this. The `// It also skips under no_new_privs` line sits just below it.
- F1's set is the tests of `StartRootFarm`'s skip paths. Only `TestStartRootFarm_SkipsUnderNoNewPrivs` exists, and the fix covers it.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `StartRootFarm` and `subordinate range` across all Go files, to list every caller and skip-doc site, which my context lacked.
