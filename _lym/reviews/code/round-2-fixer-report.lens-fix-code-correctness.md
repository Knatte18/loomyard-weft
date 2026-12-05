```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fixer's change to `internal/reedcli/cli.go` (F1) for correctness.

No findings.

- **Value:** `areacli.HostAttachCommand` is `"reed"` (`internal/areacli/hostexits.go:28`), so cobra's group name and the pre-run skip behave exactly as before.
- **Input run:** the window's argv `reed attach --hub … --worktree …` parses against `Use: areacli.HostAttachCommand`. The root's `cmd.Name()` is `"reed"`, which equals the constant, so the skip still returns nil.
- **Caller check:** no signature changed, and `areacli` was already imported in `cli.go`, so no import cycle can arise. `go build` and `go vet` on `./internal/reedcli` passed, and the gate run on `./internal/reedcli` reported 0 failed.
- **Tests:** the fix added none, and the finding is a consistency fix rather than a coverage gap, so no red-check applies.
- **Config names:** the `"reed"` arguments to `reedengine.LoadConfig` at `internal/reedcli/cli.go:118` were correctly left alone, since they name the config module.

Further tool calls: none. My context already held every file and result I needed.
