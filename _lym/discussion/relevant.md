# Relevant code

- `internal/dobbyengine/tasksetting.go` `TaskSettingChain`, `LookupWithSource`, `LookupPlanAhead`, `ownTaskSetting` — the one per-task lookup whose chain gains entry places
- `internal/hubgeom/tasksetting.go` `TaskSettingChain` — builds the chain from `ParentOf` today; moves to the board's project links
- `internal/boardengine/parentbeam.go` `ParentBeam`, `BeamUnder` — walks an entry's project links, the walk the new chain follows
- `internal/boardcli/runsettings.go` `prepareRunSettings`, `refuseRunSettingsCaller`, `validateRunSettings` — the caller check and validation the `account` field joins
- `internal/shuttleengine/claudeengine/accountpick.go` `pickAccount`, `resolveAccount`, `hasHeadroom`, `blockingResets`, `loggedIn` — the weighted pick and pin resolution replaced by the value rows and the `auto` pick
- `internal/shuttleengine/claudeengine/accountswitch.go` `Claude.SwitchAccount` — the usage-limit switch limited to `auto` rows
- `internal/shuttleengine/claudeengine/accountenv.go` `resolveLaunchAccount`, `accountEnv` — applies `CLAUDE_CONFIG_DIR` at launch
- `internal/shuttleengine/claudeengine/accountverbs.go` `RecordStatusLine` — returns the status bar's account line that D13 reshapes
- `internal/shuttleengine/accountrelaunch.go` `Run.switchAccountAtLimit` — hands a false switch to the API-error retry, where D9's wait goes
- `internal/shuttleengine/apierrorretry.go` `Run.retryAPIError` — re-sends a usage-limited turn as an API error and ends the run, which a fixed account must not
- `internal/configengine/set.go` `Unset` — removes machine-layer keys with no load, the way forward D4 names
- `internal/orchengine/restart.go` `restartOnTurnEnd` — the orch's usage-limit wait when no switch happens
- `docs/reference/claude-accounts.md` — the account doc to rewrite
- `pattern/PATTERN-config-layers.md` — the per-task section whose chain and board-field rule change
