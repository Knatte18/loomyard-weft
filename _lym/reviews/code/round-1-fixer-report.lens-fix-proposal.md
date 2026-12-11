```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out.

**1. MEDIUM: F1, `codeRunTentAccount` doc, "the still open session of that name", and the summary's "still open `lym shuttle open` session"**
"Still open" only means that no exit marker exists, and only `endSessionLine` writes that marker after the provider exits.
- A strand ended by `lym reed remove`, a killed pane or a reboot leaves `strand.json` with no marker. Nothing reads or sweeps `shuttle-open` apart from the new `findOpenSession`.
- A later strand that reuses the name and that shuttle neither ran nor opened then takes the dead session's account, not the fresh-launch account. If that account has since been unregistered, the code run refuses.
- This is the stale-record problem that F2 (held by the parent) raises for run records, now on a second path.

**2. LOW: F1, `openedTentAccount` calling `launchedTentAccount(reader, sessionDir)` for any recorded open**
`Codex.OpenLaunch` ignores its dir (`codexengine.go:355`), so `Open` now leaves a codex session directory holding `strand.json` and no `account.json`.
- Take a codex session opened with tenting off, or before the policy declared `account_dir`. Its revival or code run used to fall back to `NextTentAccount`.
- It now refuses with "names no account; way forward: start the session afresh". A fresh codex start never records an account, so that step cannot clear the refusal.
- Codex shuttle runs already refuse this way, so the new case is only opened sessions.

**3. LOW: F5, the docs around `NextTentAccount`**
A real launch refreshes stale usage readings before it picks, and this read now does not. With stale readings, an `auto` pick can therefore differ.
- These still say it is the account a launch takes now: the `TentAccountReader.NextTentAccount` doc, "decided as that launch would decide it now" in `claudeengine/tentaccount.go`, and `shuttleengine/doc.go`.
- `launchConfigDir`'s "An auto pick may differ at the launch when the usage records change in between" leaves out the `takeReadings=false` case.

**4. LOW: F6, `shuttleengine/doc.go` placeholder list**
The new item was appended without removing the earlier conjunction, so the series reads "and `tmpdir`, …; and `account_dir`, …".

I found no breaking case for F3, F4, F7, F8, F9 or F10.

Tool calls:
- grep of `codexengine`, `creelFlagDirForHook` call sites and `hubgeom.TentAccounts`: my context did not show whether codex opens record an account or which reader revivals get.
- grep of `creelFlagDirForHook`'s body and other users of `shuttle-open`: my context lacked when claude skips `account.json` and whether anything else sweeps opened-session directories.

No throwaway repositories created.
