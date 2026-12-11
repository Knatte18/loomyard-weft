```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix change set (F1, F3–F7, F9, F10).

**1. MEDIUM — `internal/shuttleengine/tentaccount.go` `openedTentAccount`, with `open.go` writing `strand.json` for every engine**

An opened Codex session's revival or code run now refuses where it used to resolve.

- Codex's `OpenLaunch` ignores the session directory (`codexengine.go:355`, `_ string`), so no `account.json` is written there.
- `Open` still records `strand.json` for it.
- The revival finds that directory, calls the hub's Claude reader (`hubgeom.TentAccounts`), gets `found=false`, and fails with "the launch recorded in … names no account". Before the fix it fell back to `NextTentAccount`.
- The refusal's way forward, "start the session afresh, so its launch records the account", cannot work for Codex.
- This is reachable when the session was opened while tenting was off, or before the policy declared `account_dir`, and is revived afterwards. A tented Codex open under `account_dir` already refuses at launch.
- Runs of a non-account engine already refused this way before the fix; for opened sessions it is new.

**2. LOW — `tentaccount.go` `codeRunTentAccount`, the `!ended` filter, and the doc "the still open session of that name"**

A dead opened session can still count as open.

- The exit marker is written only by the pane line (`endSessionLine`) after the provider exits.
- A strand ended by `lym reed remove` or a killed window leaves `strand.json` with no marker, and nothing sweeps `shuttle-open/`.
- A later strand with the same name that shuttle neither ran nor opened then takes the dead session's account, or refuses if that account has since been unregistered. It should take the fresh-launch account.
- The doc comments and `_lym/landing/summary.md` ("a still open `lym shuttle open` session") claim more than the code checks.

No other findings. The changed signatures (`launchConfigDir`, `unboundAccount`, `revivalTentAccount`, `codeRunTentAccount`) hold at their callers, and the F3, F4, F5, F7 and F10 paths behave as stated.

Tool calls:
- `grep` for the `OpenLaunch` implementations and claude's `creelFlagDirForHook` branch: my context lacked Codex's `OpenLaunch`.
- `grep` of `hubgeom.TentAccounts` and other `shuttle-open`/`strand.json` users: my context lacked the reader's wiring and any other consumer of that directory.

No throwaway repositories created.
