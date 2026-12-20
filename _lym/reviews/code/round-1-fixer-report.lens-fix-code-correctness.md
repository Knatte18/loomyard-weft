```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code and tests the fix changed.

no findings

The fix changed one bullet under `## Left as they are` in `_lym/landing/summary.md`. It changed no code, signature or test.

The bullet's claim that all four named tests build a hub and no pair agrees with what the context shows:
- `TestViewBoard_AppliesEachWriteKind` and `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` each call `hubforge.CopyHub` once and add no worktree pair. The farm test's `pairFarmMachine` pairs an SSH machine, not a worktree pair.
- The grep over `internal/viewcli/*_test.go` shows one `CopyHub` and no `seedRun` or `AddPair` call in the serve and dev-open test files.

I made no further tool calls.
