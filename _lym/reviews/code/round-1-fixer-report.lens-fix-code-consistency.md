```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Findings whose set I left unchecked: none (F1, F3, F5, F6 and F10 were searched; F4, F7, F8 and F9 are single sites).

**1. MEDIUM: `internal/shuttleengine/claudeengine/doc.go:167`, left stale by F5**
- Summary: the package doc says "Every judgment of the accounts first takes a usage reading itself of each account whose reading is stale."
- Evidence: `NextTentAccount` now calls `launchConfigDir(false)`. In the unbound case that judges through `judgeStoredAccounts` and takes no reading, and in the bound case it skips `refreshStaleReadings`.
- The sentence also contradicts the line F5 added to the same file: "Asking for the latter judges the stored usage readings and takes none."

**2. MEDIUM: F1's opened-session lookup (`tentaccount.go` `openedTentAccount`, `open.go` `saveOpenRecord`), for engines with no launch account record**
- Summary: `Open` now writes `strand.json` for every engine, but Codex writes no `account.json`, so a revival or code run of an opened Codex session now refuses where it used to take the fresh-launch account.
- Evidence: `codexengine.go:355` `OpenLaunch(_ string, ...)` ignores the session directory. `writeLaunchedAccount` exists only in claudeengine.
- The lookup finds the Codex record, and `launchedTentAccount` returns "names no account".
- Its way forward, "start the session afresh, so its launch records the account", cannot be carried out for Codex.
- It disagrees with the change description's "Whatever engine the pane ran, a revival or code run gets that engine's account and variables."
- Reach is narrow. The policy must declare `account_dir`, and the Codex session must have opened untented, since a tented Codex open already refuses under such a policy. The switch or policy must then change before the revival or code run.
- Codex shuttle runs already behaved this way before the fix.

Tool calls (read-only, no throwaway repositories created):
- Searched `internal` and `docs` for opened-session and run-record wording: my context lacked the sites outside the changed files.
- Searched claudeengine for usage-reading docs, and `internal` for register-verb literals and `launchConfigDir`/`unboundAccount` callers: the F5 and F10 sets were not all in context.
- Searched for placeholder lists and the old account-refusal wording: the F3 and F6 sets were not all in context.
- Searched codexengine for `OpenLaunch` and account records: my context did not show whether Codex writes `account.json`.
