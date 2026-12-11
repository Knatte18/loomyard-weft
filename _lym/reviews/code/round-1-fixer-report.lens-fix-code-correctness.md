```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the F1/F4 change set for code correctness. One finding.

**LOW:** `internal/shuttleengine/tenter.go` `CodeRunConfinement` and `RevivalWrap` (`dirs.Records`), and `internal/claudecli/machine.go:346` (`cfg.RecordsDir`).
- **Summary:** no test catches F1's defect coming back at these three call sites.
- **Evidence:** `TestCodeRunConfinement` and `TestRevivalLine` call the inner `codeRunConfinement` and `revivalLine` with a hand-passed records root. The only test of `operatorLaunchInTenter` that the fixer's grep of `internal/claudecli` tests showed stops at the config-load refusal. Putting `dirs.Anchor` or `location.AnchorPath()` back would pass the changed tests. The red-check broke only the runner path, the `LoadConfig` assignment and the empty-root refusal.

Otherwise the code holds:
- **Callers:** the hub `NewRunner`, `RevivalWrap` and code-run callers I traced build their config from `fabricengine.ConfigDirs`. The standalone ones have no Bolt checkout, so `forAgent` returns before the new empty-root check.
- **Empty root:** declaring either records placeholder with an empty root now fails before `dotgit.Read("")` is reached.
- **Tests:** the three changed tests failed with their code broken, and the tree was clean after the restore.

Throwaway repositories created: none.

Tool calls:
- One Bash read of `internal/areacli/inside.go`, `internal/gatecli/tenting.go` and a grep for code-run callers: my context had only their call lines, and I needed to know whether any can start from a worktree with no records sibling.
