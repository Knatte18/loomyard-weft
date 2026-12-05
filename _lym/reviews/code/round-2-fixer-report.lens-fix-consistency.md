```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change (`Use` and the pre-run skip in `internal/reedcli/cli.go` now take `areacli.HostAttachCommand`).

The change set agrees with its surroundings. The two edited sites are the only ones in `reedcli` and `areacli` that compare or declare the group name for the attach host form. The remaining `"reed"` literals in non-test files are `reedengine.LoadConfig` / `configengine.KeyName` arguments, the config module name the review said to leave alone (`internal/reedcli/keynames.go:9`, `internal/reedcli/list.go:83`, `internal/reedcli/watchdog.go:348`, `internal/reedcli/cli.go:118`, `internal/areacli/inside.go:247`). The comment above the constants in `hostexits.go` ("each is declared once, here") now holds for the attach host form.

**LOW** — `internal/reedcli/remove.go:68`: `args := []string{"reed", "remove", guid, ...}` spells the reed group's command word as a literal, though the group's `Use` is now `areacli.HostAttachCommand`.
- A rename of the constant would break the detached remove child without anything catching it.
- This is outside the attach host form, so the review's F1 and the comment in `hostexits.go` do not cover it.
- The constant's name and comment tie it to the attach host form, so reusing it here would also misname it. I am reporting the leftover literal, not proposing a fix.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep -rnE '"reed"'` over `internal/reedcli` and `internal/areacli`: to find twin literals of the command word, which my context lacked.
