```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (F1–F5) for twins and cross-references left stale.

**Finding 1: LOW.** The in-pane hand-off text in `internal/beamcli/cli.go:348-349` and `internal/orchcli/doc.go:48-49` is stale.
- **What the text says:** the beam help says the detached process "runs once the verb exits, so the relaunch never ends its own caller". The orchcli doc says the verb "checks and relaunches once it exits".
- **What the fix changed:** the F1 fix makes the move leave the orch unmoved when its starter still runs after the 30s cap, which is the case when `lym beam start --all` runs long. `moveaccount.go`, the `move-account` help text and `_lym/landing/summary.md` were updated for this. The two texts above were not.
- **The evidence:** both phrases promise a relaunch unconditionally. The first is now false for a long `--all` run.
- **Where the gap shows:** `internal/orchcli/doc.go` line 56-58 (`StartAccountMove`) is also silent on it.
- **Suggested wording:** add one sentence to each saying a starter still running after the wait leaves the orch unmoved, with the reason in the watch log.

**Not a finding:**
- `proc/doc.go` and `proc_windows.go` agree on `IsAncestor`.
- `ParentPID`'s Windows comment ("Linux only") is about a different function.
- `claude-accounts.md` agrees with the beam help.

No throwaway repositories created.

Tool calls (2):
1. `grep` for hand-off, `IsAncestor` and `outlive` wording across docs and help: to find twins of the changed text that my context lacked.
2. `sed` of `internal/orchcli/doc.go` 44-58 and `internal/beamcli/cli.go` 344-352: to read the exact twin wording.
