```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every site that declares the reed command word.

No findings. The review's premise is one pair, the areacli constant and the reedcli group name, and the fix covers it. In `reedcli/cli.go` no `"reed"` literal is left as a command name; the two that remain are the `LoadConfig` and `KeyName` config-module arguments the review said to leave.

Other places spell the command word as a literal. Each is outside the premise: it builds argv for a different verb, not the attach host form, and the review's fix names only `cli.go`'s root `Use` and the pre-run skip list.
- `internal/kwinplace/child.go:57,95`
- `internal/reedengine/panebin.go:157,185,215,374`
- `internal/reedengine/spawnwatchdog.go:58`
- `internal/reedcli/remove.go:68`
- `internal/termwindow/termwindow.go:157`
- `internal/vscode/config.go:237`

`termwindow.go:157` and `vscode/config.go:237` are the nearest. Both build `reed attach` argv for the attach verb the review's premise covers, one for a Windows Terminal window and one for a VS Code config. They are not the Konsole `-e` argv that `openHostWindow` builds. The comment at `hostexits.go:24-25` says each name is declared once "here". These two copies make that sentence false for the command word and the verb. The review did not name them, and the sibling flag and verb constants were already left the same way in round 1, so I rate this LOW and not a defect of the fix. The fixer could leave it. `termwindow` and `vscode` may not be able to import `areacli` without a cycle, but I did not check that.

I created no throwaway repositories.

Tool calls:
1. `grep -rnE '"reed"' internal cmd --include=*.go | grep -v _test.go`: lists every non-test `"reed"` literal. My context had no such list, only `cli.go` and the `hostexits.go` constants.
