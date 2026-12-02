# Relevant files

- `internal/beamsetting/beamsetting.go` `AccountKey`, `AccountDefault`, `AccountAuto`, `TaskKeys` — names the account setting and its values, where `default` goes and task_account joins
- `internal/shuttleengine/claudeengine/accountpick.go` `hasHeadroom`, `expiringQuota`, `pickAccount`, `nextAutoPick`, `loggedIn` — today's threshold check and pick, replaced by the forecast and the per-session pick
- `internal/shuttleengine/claudeengine/accountrow.go` `settleRow`, `decideRow`, `resolveSetting`, `pickRow`, `checkHeldRow` — the per-worktree row resolved at launch
- `internal/shuttleengine/claudeengine/accountstore.go` `usageRecord`, `mergeUsage`, `writeUsage`, `recordBlocked`, `readUsage` — per-hub usage records that move to the machine-wide store
- `internal/shuttleengine/claudeengine/accountconfig.go` `RegisteredAccount`, `registeredAccounts`, `checkAccountLayers`, `retiredKeysHeld` — claude.registered_accounts, its thresholds and the retired-key handling it joins
- `internal/shuttleengine/claudeengine/accountenv.go` `resolveLaunchAccount`, `accountLaunch`, `launchConfigDir` — where a launch exports or unsets CLAUDE_CONFIG_DIR
- `internal/shuttleengine/claudeengine/accountverbs.go` `SetAccount`, `ShowAccounts`, `AccountOverview`, `RecordStatusLine`, `parseStatusLine` — the account verbs and the status line recording
- `internal/shuttleengine/claudeengine/usage.go` `SessionUsage` — transcript token reading, considered and not used for rate attribution
- `internal/shuttleengine/accountkeeper.go` `AccountKeeper`, `AccountOverview` — the engine-neutral account capability dobby, batten and board reach
- `internal/claudecli/cli.go` — the `lym claude` verbs, the status line verb among them
- `internal/dobbyengine/tasksetting.go` `LookupAccount`, `lookupWithPlace`, `entryTaskSetting` — the one per-task lookup that gains task_account
- `internal/dobbyengine/template.yaml` — beam.account's template default and comment
- `pattern/PATTERN-config-layers.md` — machine layer, per-task settings and the value-rename walk
- `pattern/PATTERN-lym-files.md` — where state may live, changed for machine-wide state
- `pattern/PATTERN-reed-panes.md` — the interactive-spawn rule D4 keeps
