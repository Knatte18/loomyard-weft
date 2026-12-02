```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I traced each changed function and branch with one concrete input, and found nothing wrong.

no findings

- **`RenameBoardPolicySkill`:** the pattern keeps the next character as `$1`, and the `FindAllIndex` count matches what `ReplaceAll` does. `ly:board-policy-extra` stays unchanged, and `ly:board-policy` at end of file is renamed through the `$` branch.
- **`reedengine.RenameBoardPolicySkill`:**
  - **Absent base file:** with no base file, `existing` is nil and `rewritten` comes back nil. `applyReinterpretations` then sees `bytes.Equal(nil, nil)` and writes nothing, only the marker.
  - **Missing worktree file:** `ErrNotExist` is skipped. Other read errors return an error, which the walk wraps as a `FileError`.
  - **Callers:** the one registration, in `configreg.go`, now sets `RunsWithoutFile: true`.
- **`AddTemplateExcludePaths`:**
  - **Null node:** a null node with `Tag = "!!str"` and `Style = 0` emits `warp_exclude: <paths>`. The red-check showed `!!null` appearing when the tag line was removed.
  - **Pinned bytes:** the multi-key row pins the comment and the other keys byte for byte, and it passed.
- **`projectSkillPath` in `codexengine`:**
  - **Walk:** it checks the dir, stops after a dir that holds `.git`, and stops when the parent equals the dir. Relative anchors end at `.`.
  - **Test:** the new test fails with the stop-at-`.git` check broken, as the red-check showed.
  - **Residue:** with no `.git` anywhere above, the walk reaches `/`. That is a theoretical difference from Claude's listing and not a defect.
- **`resolveSessionScope`:**
  - **Rows:** the Orch and BoardSession rows preload `board-policy`, so they get no override. The Opened and Darn rows get `"board-policy":"off"`.
  - **Template:** the `agentconfig` template and both reed templates name `board-policy`, so the real sessions that preload it stay on.
  - **Override count:** `overrides` is now non-empty whenever the scope is enabled. The gate passed, so no other test pinned an empty map.
- **`usersetup.go` and `usersetup_test.go`:** `filepath.Dir(filepath.FromSlash(".claude/skills"))` gives `.claude`, so the test's fixture path is unchanged. `skillsDirName` is still used in both `claudeengine` and `codexengine`, so neither has an unused constant.
- **`target.go`:** the constant concatenation compiles and yields the same string as before.

Calls made:
1. Read `internal/hubreconcile/reinterpret.go` lines 40–110 and grepped the templates for `board-policy`. My context lacked how the walk treats a nil `existing` with nil `rewritten`, and whether the templates preload `board-policy`.

I created no throwaway repositories.
