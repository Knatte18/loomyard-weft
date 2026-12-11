```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code the fix changed (F1, F3, F4, F7, F9).

No BLOCKING or MEDIUM findings; three LOW.

1. **LOW**: `internal/reedengine/panebin.go`, the new `!isPlainFileName(guid)` skip in `removeLaunchScripts`.
   - No test covers it, and it guards against data loss.
   - Remove the skip and a GUID such as `../../x` from an edited `reed.json` deletes any reachable `*.sh` file, yet every test still passes. Every `TestLaunchScriptCleanup` row uses plain GUIDs, and the added `../escape` row drives only `stageLaunchScript`.

2. **LOW**: `internal/reedengine/spawn.go`, the `scriptStep` text in the control-character refusal.
   - For a strand whose GUID is not a plain file name, `stageLaunchScript` now returns the composed line with the launch directory resolved and writable.
   - If that line holds a control character, the refusal still says "make the launch script directory … writable if it is not", which cannot help. Only the `lym reed remove` alternative works.

3. **LOW**: `internal/pairteardown/teardown.go`, `removeGoneLaunchScripts` and the `endReedSession` comment saying the scripts "are deleted too".
   - The anchor subpath comes only from the marker in the records sibling.
   - In a subpath-anchored hub where that sibling was also removed by hand, `NamedWorktree` falls back to `"."`. `RemoveLaunchScriptDir` then removes a directory that does not exist and returns nil, so the real scripts stay and nothing is logged.

What held:
- **F1:** `../escape`, `.`, `..` and the empty string are all rejected.
- **F3:** a missing launch directory needs no `MkdirAll`, since the probe judges the nearest existing directory.
- **F4:** the `gone` path is reached from both `EndSession` and cancel.
- **Tests:** the red-checks shown in context cover the added tests.

Tool calls:
1. Read `taskWorktreeGone` and the `endSession` call sites in `internal/pairteardown`; my context did not show when `gone` is true.

No throwaway repositories created.
