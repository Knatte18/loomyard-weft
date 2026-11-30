```yaml
lens: fix-proposal
outcome: reported
```

No findings.

The F26 proposal holds. `mayHoldWork(".vscode/")` with no `.vscode` written path returns true, since the entry is no link, no `.lym` and no lock directory (`internal/fabricengine/clone.go:1216-1232`). So the edited row's `.vscode/, secret.env` is what the code yields, in git's sorted order. With `&Workspace` installed, `ignoredWork` expands `.vscode/` because the written paths share its prefix, and `mayHoldWork` drops `.vscode/settings.json` and `.vscode/tasks.json`. That leaves `.vscode/launch.json` alone, so the moved assertion is sound.

The F27 proposals also hold:
- **Card 3:** `Render` reads the file target's path before both the `held` check and the exclude-list switch, so a directory at `CLAUDE.local.md` fails `Made` and `TookIn` whatever the target holds. An empty or ignored directory at the prime's `CLAUDE.local.md` is invisible to git status, so the pull's dirt check does not see it. In fabricengine, the warp exclude list is used only to seed exclude lines and to name lym's own ignored files (`clone.go:1087`, `junction.go:121`, `warpexclude.go:66`). I found no refusal of a tracked excluded path, though I did not read `warpexclude.go:66` itself. The fixer leaves that fact unverified.
- **Card 2, line 189:** with the records lock directory missing, the first spawn reads the pair as a task, and the second has no origin record. If `isBeam` were broken, the seed would regenerate. `hubWorkspaceFolders` would still write no beam file, either because its record read fails or because it finds no record. The launch target would become `BeamWorkspacePath`, which is what the `CodeLauncher` assertion catches.
- **Card 2, line 191:** `writeSettings` returns the `os.ReadFile` error for a directory (`internal/vscode/config.go:110-111`), and that error's text names the `settings.json` path.

Tool calls:
- One grep of `mayHoldWork` and the warp exclude list's uses in fabricengine. My context had `ignoredWork` but not `mayHoldWork`, which decides whether `.vscode/` is named, and had no search for fabric code that refuses a tracked excluded path.
