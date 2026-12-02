```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code through the correctness lens.

No findings.

I ran each changed path by hand against the code the context shows. The gate runs and break-and-restore checks that were already in the context back these up.

- **F1:** `socketKey` now waits until `ListSessions` returns an `IsNoServer` error. The closure's `err` is local, so the earlier `kill-server` error is not shadowed. The "ASocketNothingEverStarted" row is untouched.
- **F2:** The loop now `continue`s on `-u` and checks the `-t` value on a set. Reverting `windoworder.go:256` produced `want -t =worktree:` failures in both `OpenWindow` and `AttachArgv`, so the row catches the regression.
- **F3:** The wait uses the same `filepath.Base(e.cfg.Shell)` that `openPane` uses elsewhere, so the expected command name is consistent. The `path/filepath` import is in place.
- **F4:**
  - The new tier0 row scripts a read-back error with a window id of `@7` and expects `WindowResult{@7}`.
  - With both read-back branches disabled it failed, and so did the sibling global-scope row, which is expected.
  - The `seconds` field and the `"0"` guard are gone from the tier2 table, and nothing else reads them.
- **F7:** The `noSession` row kills the session before `recordTmuxCalls` and returns before the success assertions, so no success-path field is read after it. With `requireSessionLocked` disabled it failed at `window_integration_test.go:216`, so the row catches the regression. `errors` is still imported and used.
- **F5:**
  - `wantBreaks` is built in `list-panes` order, and the read happens before the `sessionGone` kill, so the row that kills the session does not hit a failed `list-panes`.
  - Reversing production's loop failed with `[%16 %18], want [%18 %16]`, so the order is now pinned.
  - `slices` is still imported and used.
- **F6:** The deleted subtest's behaviour is the `list-panes failure still reaches kill-session` row of `TestReapSession_CallOrdering_RealTmux`. The parent test is still valid.
- **F8:** The header claims hold:
  - `follow_integration_test.go` and `ownwindow_integration_test.go` each hold exactly one `newSharedServerEngine` use, so "older tests on a cold session, newer ones on the shared server" is plausible.
  - The `MarkRemoteControlOn` and `markPaneRemoteControlOnVia` references exist in `remotecontrol_integration_test.go`.
  - `serverIdentityLocked` is exercised in `tmuxconf_integration_test.go` at line 87.
  - I did not check `guardBootSessionLocked` or `spawn_integration_test.go`.

Throwaway repositories created: none.

Tool calls:
1. One `grep` and `head` over `follow_integration_test.go`, `ownwindow_integration_test.go`, `remotecontrol_integration_test.go`, `tmuxconf_integration_test.go` and `strand_integration_test.go`. I needed this to check the F8 header claims about which tests live in those files, which the context did not hold.
