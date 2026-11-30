```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims, checking each claim the fix added to cards 2 and 3 against the code at HEAD.

No findings.

Claims checked and found to hold:
- **`.vscode/` stays one entry with no builder.** `ignoredWork` (`clone.go:1174`) expands a directory only when a written path sits under it. `mayHoldWork` (`clone.go:1216-1233`) keeps `.vscode/` and its trailing slash. `.vscode/` sorts before `secret.env`.
- **With `&Workspace` installed, the clone names `.vscode/launch.json` alone.** The written prefix expands `.vscode/`, and `mayHoldWork` drops the two editor paths.
- **No settings state fails `Build` once `Check` passed.** `WorkspaceSettings` returns settings that are no JSON object unchanged (`workspace.go:89-92`). `BuildWorkspace` refuses only members named `folders` or `settings`. `WorkspaceTasks` panics and returns no error (`config.go:216-218`).
- **`internal/ideengine` tests already import `internal/gitkit` and `internal/hubforge`.** Three test files import each.
- **`checkBeamWithoutReadableOriginOpensBareFolder`.**
  - `hubWorkspaceFolders` lists a pair whose record read fails as unrecorded, and an absent record as no beam (`hubworkspace.go:442-448`).
  - So a broken `isBeam` would still write no beam file. It would move `launchPath` to `BeamWorkspacePath`, which the `CodeLauncher` assertion (`spawn_hub_integration_test.go:489-490`) catches.
- **`checkPrimeSettingsReadFailure` fails at the config write.** `Spawn` calls `seed` (`spawn.go:69`), and `seed` runs `writeWorktreeConfig` (`spawn.go:125`) before `RegenerateHubWorkspace` (`spawn.go:136`). `writeSettings` returns the `ReadFile` error for a directory (`config.go:110-111`), and that error carries the `settings.json` path.
- **The heddle provocation in card 3.**
  - `Render` reads the target path (`render.go` `os.ReadFile(path)`) before its held check and its exclude switch.
  - `Made` and `TookIn` both return the render error (`seam.go:33-35`, `68-69`).
  - `AGENTS.md` is a re-render path of the claude-file target (`target.go:78`).
  - `TookIn` selects only by re-render path or import (`seam.go:59-66`).

Further tool calls:
1. Read the tail of `checkBeamWithoutReadableOriginOpensBareFolder`, `Spawn` and `mayHoldWork`, which my context lacked: the check's remaining assertions, `Spawn`'s order of seed and launch, and how a whole ignored directory is judged as work.
