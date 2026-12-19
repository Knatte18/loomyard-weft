```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set (F1–F4).

Sets left unchecked: none.

**LOW: `_lym/landing/summary.md`, the new `## To check` bullet (F3): the list of unrun tests is missing `TestGateRedFirst_Dotnet`.**
- The bullet says the change's own check did not run "two tests that carry `//lym:only upkeep`", and its `-run` pattern names only those two.
- `internal/gatecli/redfirstdotnet_integration_test.go:35-44` has a third one. `TestGateRedFirst_Dotnet` carries `//lym:only upkeep` and calls `dotnetFixtureFiles`, so it goes through the reshaped `requireDotnetTestPackages` probe.
- `TestGateTest_DotnetFixture` is in the bullet for the same reason: its own body is unchanged and only the shared probe under it changed.
- It passed in the after run (`.scratch/after-full.out:5206`, `--- PASS: TestGateRedFirst_Dotnet`).
- The fix is to name all three without giving a count, and add it to the pattern: `-run '^(TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks|TestGateTest_DotnetFixture|TestGateRedFirst_Dotnet)$'`.
- I did not run that three-test call.

No other findings. The diff's comments hold no other probe or start count, and the `internal` and `docs` hits for the removed names that my search showed are only in research reports.

Tool calls:
1. Read the branch diff for `internal/gatecli`, the `lym:only` markers and leftover references; my context had only the edited files, not the whole change set or other files.
2. Searched for callers of the probe and fixture helpers; my context showed only the callers in one file.
3. Read the markers in `redfirstdotnet_integration_test.go` and its result in `.scratch/after-full.out`; neither was in my context.
