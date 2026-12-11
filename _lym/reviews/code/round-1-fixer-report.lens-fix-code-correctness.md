```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I traced each changed sentence against the code:
- **F1 (line 72–73)** is correct. "its start is refused when a write grant reaches such a directory" matches the code: `checkSessionStart` (`internal/shuttleengine/tenter.go:254`) refuses the start when `report.Writable` is non-empty. `guardedPaths` adds `filepath.Join(userStateDir, lymdirs.ReedLaunchDirName)` (tenter.go:295), so a write grant reaching that directory, or a parent such as the user state dir, is refused.
- **F2 (bullet at line 84)** is correct. Saying "Its path is added to `shuttleengine`'s guarded paths" matches tenter.go:295. The teardown names `pairteardown` (`removeGoneLaunchScripts`, reedsession.go:117) and reed's `Down` (lifecycle.go:886); both call `RemoveLaunchScriptDir(anchor)`. Both deletions are best-effort, logged at Warn on failure, but the bullet only states which code deletes the directory, as the text before the fix did.
- **F3 (line 12)** is correct. "The Rule names the exceptions, each in a bullet below." The Rule line names two exceptions, and each has its own bullet (lines 47 and 53).

The fix added no test, so there was no red-check to run, and it changed no code that has callers.

Tool calls:
- `sed` of `internal/pairteardown/reedsession.go:110-130` and `internal/shuttleengine/tenter.go:250-300`. My context had only grep hits for these, not the bodies of `removeGoneLaunchScripts` and `checkSessionStart`.

No throwaway repository created.
